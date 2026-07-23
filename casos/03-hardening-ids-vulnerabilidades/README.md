# Caso 03 — Hardening, IDS y Gestión de Vulnerabilidades (Linux + Windows Server)
`IDS/IPS` · `SSH Hardening` · `Vulnerability Assessment` · `Active Directory Security`

## TL;DR

Auditoría de seguridad en dos entornos distintos: un servidor Debian expuesto y un dominio Windows Server con Active Directory. En Linux se instala y configura Snort como IDS, se endurece SSH con autenticación por clave pública, se escanea la superficie de ataque con Nessus (tres CVEs identificados con severidad alta/media) y se audita el sistema completo con Lynis para priorizar las correcciones más críticas. En Windows Server se analiza el vector Pass-the-Hash y se despliega Microsoft LAPS como contramedida estructural. El hilo conductor es siempre el mismo: entender primero cómo se rompe algo para luego decidir qué reforzar.

---

## Parte 1 — Linux Server (Debian)

### 1. IDS con Snort: regla propia sobre tráfico ICMP

Instalo Snort en Debian 13 — no está en los repositorios oficiales, así que la instalación fue manual (dependencias y estructura de directorios a mano). Una vez operativo, escribo una primera regla propia para validar que el motor funciona antes de pasar a detección real:

```
alert icmp any any -> any any (msg:"uoc - ping"; sid:1000001; rev:1;)
```

Genero tráfico ICMP desde otra máquina y confirmo las alertas en el log en tiempo real con `tail -f /var/log/snort/alert`:

![Snort detectando tráfico ICMP](img/01-snort-regla-deteccion.png)

La clave de escribir reglas propias en vez de usar solo las del community ruleset es que eso demuestra que entiendes la sintaxis y la lógica de detección — esencial cuando las reglas genéricas generan demasiado ruido o cuando necesitas detectar tráfico específico de tu entorno.

---

### 2. Hardening SSH: autenticación por clave pública

Reviso `/etc/ssh/sshd_config` y aplico un conjunto de directivas orientadas a los vectores de ataque más habituales. Los cambios críticos, y el por qué de cada uno:

- **`Port`** movido del 22 estándar → reduce drásticamente el ruido de bots automatizados
- **`PermitRootLogin no`** → elimina el acceso directo como root, forzando siempre a pasar por un usuario intermedio
- **`MaxAuthTries 3`** → corta la conexión al tercer fallo, mitigando fuerza bruta
- **`LoginGraceTime 60`** → ventana de autenticación limitada
- **`PasswordAuthentication no`** → elimina el vector de fuerza bruta sobre contraseña por completo
- **`PubKeyAuthentication yes`** → autenticación exclusiva por par de claves

Genero el par RSA de 4096 bits desde el cliente:

```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id -p <puerto> usuario@servidor
```

![Generación de claves RSA](img/02-ssh-keygen-rsa.png)
![Configuración de sshd_config](img/03-ssh-config-nano.png)

La prueba final confirma que la autenticación por contraseña ya no es posible y que el acceso por clave funciona:

![Conexión exitosa con clave, contraseña rechazada](img/04-ssh-conexion-clave.png)

> 🔵 **Esto cierra directamente el vector del Caso 04:** si en el entorno Windows hubiera habido SSH configurado así en vez del FTP mal parcheado, el buffer overflow de Konica Minolta no habría tenido nada de superficie útil donde apoyarse.

---

### 3. Escaneo de vulnerabilidades con Nessus

Configuro un escaneo de red básico contra el servidor con Nessus Essentials:

![Configuración del escaneo Nessus](img/05-nessus-scan-config.png)
![Resultados del escaneo SSL/TLS](img/06-nessus-resultados-ssl.png)

Los hallazgos más relevantes, priorizados por severidad:

![Detalle de vulnerabilidades TLS](img/07-nessus-tls-detalle.png)

| CVE/Plugin | Severidad | Vector de ataque | Mitigación |
|---|---|---|---|
| **CVE-2016-2183** (Sweet32) | Alta (CVSS 7.5) | Cifrados de bloque de 64 bits → ataques de colisión en sesiones TLS largas | Deshabilitar 3DES/DES, priorizar AES-128/256 |
| **Plugin #104743** (TLS 1.0) | Media | Protocolo con fallos de diseño criptográfico, vulnerable a BEAST | Forzar TLS 1.2+ |
| **Plugin #157288** (TLS 1.1) | Media | Protocolo en desuso, suites de cifrado débiles, ataques de downgrade | Deshabilitar; según RFC 8996 solo TLS 1.2 y 1.3 |

![Tabla CVE detallada](img/08-nessus-cve-tabla.png)

La tabla Sweet32 (CVE-2016-2183) tiene exploit funcional conocido — existe una prueba de concepto que aprovecha colisiones de cumpleaños en cifrados de bloque pequeños. No es teoría.

---

### 4. Auditoría de sistema con Lynis

Ejecuto Lynis con privilegios de superusuario para un análisis profundo del kernel, sistema de archivos y servicios:

```bash
sudo ./lynis audit system
```

![Ejecución de Lynis](img/09-lynis-ejecucion.png)

**Resultado inicial:** Hardening Index **67/100**, 273 pruebas, 1 warning, 42 sugerencias.

![Hardening Index 67/100](img/10-lynis-hardening-index.png)

Un 67 está por encima de la media de una instalación estándar — el SSH hardening y Snort ya empujan hacia arriba — pero la auditoría señala cuatro áreas que priorizo por impacto real:

**PKGS-7392** — paquetes obsoletos con vulnerabilidades conocidas:

![Warning paquetes](img/11-lynis-warning-pkgs.png)

**BOOT-5264** — servicios systemd sin aislamiento entre ellos, lo que permitiría movimiento lateral si uno se compromete:

![Warning servicios](img/12-lynis-warning-boot.png)

**KRNL-6000** — parámetros de `sysctl` sin ajustar, relevantes contra ataques de redirección de red y reinicios no autorizados.

**AUTH-9262** — ausencia de módulo de verificación de fortaleza de contraseñas (`pam_cracklib`).

Tras aplicar las correcciones críticas (actualización de paquetes, ajuste de sysctl), Lynis confirma que el warning desaparece:

![Sin warnings tras correcciones](img/13-lynis-no-warnings.png)

**Conclusión:** el índice sube y los warnings críticos desaparecen, pero la auditoría deja claro que el trabajo real está en el aislamiento de servicios y las políticas de autenticación — la seguridad de un sistema no es un estado binario sino un proceso continuo.

---

## Parte 2 — Windows Server / Active Directory

### 5. Pass-the-Hash: el vector que LAPS corta

Pass-the-Hash es una técnica de post-explotación: el atacante captura el hash NTLM de un usuario desde la memoria de LSASS o la base SAM — sin necesitar la contraseña en claro — y lo usa directamente para autenticarse en otros hosts. El vector se vuelve devastador cuando los administradores locales comparten la misma contraseña entre máquinas: un solo hash robado da movimiento lateral por todo el dominio.

Mitigaciones estándar del sector:
- Microsoft LAPS (ver abajo)
- Restricción de cuentas admin mediante el grupo "Usuarios protegidos"
- Deshabilitar NTLMv1
- Credential Guard para aislar secretos en entorno virtualizado

### 6. Microsoft LAPS como contramedida estructural

LAPS centraliza y automatiza la gestión de contraseñas de administrador local: genera una contraseña **aleatoria y única por equipo**, la almacena como atributo en Active Directory y gestiona su rotación según GPO.

![Configuración de LAPS vía GPO](img/14-laps-gpo-config.png)
![Propiedades LAPS en objeto de equipo en AD](img/15-laps-ad-properties.png)

Por qué rompe Pass-the-Hash de raíz: sin LAPS, todos los equipos comparten la misma contraseña de administrador local — el mismo hash sirve para cualquier máquina del dominio. Con LAPS, cada contraseña (y por tanto cada hash) es diferente por máquina. Comprometer un host ya no da acceso lateral a los demás — el radio de explosión queda contenido.

---

## Reflexión general

El hilo que une las dos partes es la misma idea aplicada en capas distintas: **la homogeneidad es el enemigo de la seguridad**. En Linux, servicios sin aislamiento entre sí (BOOT-5264) permiten que comprometer uno arrastre a los demás. En Windows, una contraseña de administrador local compartida convierte un hash en llave maestra de todo el dominio. Lynis y Nessus son útiles para identificar la superficie — pero lo que de verdad reduce el riesgo es diseñar los sistemas para que cada componente comprometido tenga el radio de explosión más pequeño posible.

---

## Resumen

| Área | Técnica/Herramienta | Hallazgo o resultado |
|---|---|---|
| IDS | Snort + regla propia | Detección de tráfico ICMP confirmada |
| SSH | Hardening de sshd_config + clave pública | Autenticación por contraseña eliminada |
| Vulnerabilidades | Nessus | CVE-2016-2183 (Alta), TLS 1.0/1.1 (Media) |
| Auditoría | Lynis | Hardening Index 67→mejorado, warnings resueltos |
| Windows/AD | Pass-the-Hash + LAPS | Contramedida estructural contra movimiento lateral |

## Herramientas utilizadas
`Snort` `OpenSSH` `Nessus Essentials` `Lynis` `Microsoft LAPS` `Active Directory / GPO`
