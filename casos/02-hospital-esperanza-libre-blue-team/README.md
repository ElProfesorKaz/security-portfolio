# Caso 02 — Hospital Esperanza Libre: Blue Team
`Hardening` · `SSH Security` · `Firewall` · `IDS/IPS` · `Threat Hunting`

## TL;DR

Caso espejo del [Caso 01](../01-hospital-esperanza-libre/). Misma infraestructura, mismo entorno, pero esta vez desde el rol defensor: auditoría con Lynis, hardening de SSH (claves públicas, restricción por grupo, fail2ban), firewall con nftables, ocultación de banners de versión (Apache, BIND, Postfix), reglas IDS personalizadas en Suricata, escaneo y gestión de CVEs, captura de tráfico con Wireshark, y un honeypot tipo tarpit como medida adicional. Cada control implementado aquí neutraliza directamente una técnica usada para comprometer el sistema en el Caso 01 — la tabla al final del documento hace esa correspondencia explícita.

---

## Fase 1 — Auditoría inicial con Lynis

Antes de tocar nada, quiero una foto objetiva del estado de seguridad actual. Instalo Lynis en el contenedor `web` (accediendo desde `audit`, no directamente) y ejecuto una auditoría completa:

```bash
sudo lynis audit system
```

Aparecen dos warnings con código de error: uno en la categoría **MAIL** y otro en **PKGS**. El de MAIL resulta ser el banner de Postfix exponiendo la versión del software — el mismo tipo de fuga de información que en el Caso 01 usé para tantear el servicio SMTP (el open relay). El de PKGS son paquetes desactualizados con vulnerabilidades conocidas.

![Warnings de Lynis](img/01-lynis-audit-warnings.png)

Soluciono ambos: actualizo el sistema (`apt update && apt upgrade`) y modifico `smtpd_banner` en `main.cf` de Postfix para que no revele la versión. Vuelvo a auditar y confirmo que los warnings desaparecen.

![Warnings resueltos](img/02-lynis-warnings-resueltos.png)

> 🔵 **Contexto:** este primer paso ya cierra una de las fugas de información menores que documenté en el Caso 01 al enumerar el servicio SMTP.

---

## Fase 2 — Hardening de SSH: parámetros críticos

Con Lynis identifico las opciones de OpenSSH que deberían estar en `OK` y no en `SUGGESTION`: `MaxAuthTries`, `MaxSessions`, `PermitRootLogin`, `X11Forwarding`, `AllowTcpForwarding`, `LogLevel`. Las ajusto todas en `/etc/ssh/sshd_config` y reinicio el servicio.

```bash
sudo systemctl restart sshd
```

![SSH hardening OK](img/03-ssh-hardening-ok.png)

Para comprobar que el sistema realmente registra lo que pasa, fuerzo un intento de login fallido desde `audit` y lo busco con `journalctl`:

```bash
journalctl -u ssh | grep "Failed"
```

![Intento fallido en journalctl](img/04-journalctl-intento-fallido.png)

> 🔵 **Contexto:** en el Caso 01, el ataque de Hydra contra SSH generó cientos de intentos fallidos que, sin este nivel de logging correctamente configurado, habrían pasado desapercibidos.

---

## Fase 3 — Restricción de acceso por grupo

No basta con que la autenticación sea fuerte — también quiero limitar **quién puede intentarlo siquiera**. Creo un grupo `sshusers`, añado a `medico`, y restrinjo el acceso SSH a ese grupo:

```bash
sudo groupadd sshusers
sudo usermod -aG sshusers medico
```

Y en `sshd_config`: `AllowGroups sshusers`. Lynis confirma la directiva activa:

![AllowGroups FOUND](img/05-allowgroups-found.png)

---

## Fase 4 — Autenticación por clave pública (fin de las contraseñas SSH)

Este es el control que más directamente ataca el vector de la Fase 8 del Caso 01: si Hydra rompió la contraseña de `medico` por fuerza bruta, la solución de fondo no es una contraseña más larga, es **eliminar la autenticación por contraseña por completo**.

Desde `audit`, genero un par de claves para `medico` con el algoritmo más compatible y extendido (RSA), tamaño 2048, protegida con passphrase:

```bash
ssh-keygen -t rsa -b 2048
```

![Generación de claves](img/06-generacion-claves-rsa.png)

Transfiero la clave pública al contenedor `web` con `ssh-copy-id`, y en el `sshd_config` del web deshabilito `PasswordAuthentication`. Confirmo que la conexión funciona solo con la clave:

![Login con clave pública](img/07-login-clave-publica.png)

> 🔵 **Contexto directo:** este control neutraliza por completo la técnica de la Fase 8 del Caso 01 (`hydra ... ssh://10.10.10.10:40022`). Sin autenticación por contraseña, ese vector de ataque deja de existir.

---

## Fase 5 — Monitorización de integridad con inotify

Quiero saber si alguien toca la configuración de SSH después de este trabajo. Instalo y configuro `inotify` en modo daemon para vigilar `/etc/ssh` y registrar cualquier cambio en `/root/ssh_monitor`:

```bash
inotifywait -m -r /etc/ssh -e modify,create,delete --daemon --outfile /root/ssh_monitor
```

Provoco un cambio de prueba en `sshd_config` y confirmo que queda registrado.

![inotify monitorizando](img/08-inotify-monitor.png)

---

## Fase 6 — Hardening del servidor DNS

Cambio de foco al servicio DNS (BIND), que en el Caso 01 usé para enumerar subdominios. Una consulta directa revela la versión del software en el banner de respuesta — información que facilita a un atacante buscar vulnerabilidades específicas de esa versión. La oculto en `named.conf.options`:

```
version "none";
```

![Versión BIND oculta](img/09-bind-version-oculta.png)

Lynis marca además un SPOF: solo hay un servidor de nombres respondiendo (`Minimal of 2 responsive name servers`). Añado el servidor primario de OpenDNS como secundario en `/etc/resolv.conf`:

```
nameserver 208.67.222.222
```

![Warning DNS resuelto](img/10-dns-warning-resuelto.png)

---

## Fase 7 — Fail2ban contra fuerza bruta SSH

Aunque ya eliminé la autenticación por contraseña, añado una capa extra pensada explícitamente para el escenario del Caso 01: bloquear automáticamente cualquier IP que insista con intentos fallidos, sea SSH por contraseña o cualquier otro vector de fuerza bruta futuro.

Configuro `jail.local` apuntando al puerto real usado en el Caso 01 (`40022`), con 3 intentos fallidos como umbral y 5 minutos de bloqueo:

```ini
[sshd]
enabled = true
port = 40022
filter = sshd
backend = systemd
maxretry = 3
bantime = 300
```

Para comprobarlo, fuerzo intentos fallidos desde `audit` (reactivando temporalmente la autenticación por contraseña solo para la prueba) y confirmo el bloqueo:

![IP bloqueada](img/11-fail2ban-ip-bloqueada.png)

Verifico con el cliente de fail2ban que la IP aparece en la lista de baneados, y que desde una IP distinta (la MV Kali) la conexión sigue funcionando con normalidad — el bloqueo es específico por origen, no global:

```bash
sudo fail2ban-client status sshd
```

![Lista de baneados](img/12-fail2ban-lista-baneados.png)

> 🔵 **Contexto directo:** esto es la contramedida exacta al ataque de Hydra de la Fase 8 del Caso 01. Si alguien repite ese mismo ataque hoy, se banea a los 3 intentos.

---

## Fase 8 — Firewall con nftables

Configuro el firewall (usando la interfaz `iptables-nft` para mantener sintaxis familiar) con una política explícita:

- Permitir todo el tráfico de loopback
- Permitir entrante desde la red externa solo para DNS, SSH y HTTP
- **Registrar y descartar** cualquier intento al puerto 22 (el puerto SSH "señuelo" — recordemos que el real es el 40022)
- Rechazar el resto informando de puerto inalcanzable

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j LOG --log-prefix "Conexión SSH al puerto 22 rechazada"
sudo iptables -A INPUT -p tcp --dport 22 -j DROP
```

![Reglas nftables](img/13-nftables-reglas.png)

Pruebo una conexión al puerto 22 y confirmo que queda registrada y bloqueada:

![Intento registrado en puerto 22](img/14-log-intento-puerto22.png)

Guardo el conjunto de reglas en `iptables_usuariouoc` para tenerlo versionado.

---

## Fase 9 — Hardening a nivel de systemd

Comparo la salida de Lynis en la sección "Boot & Services" con `systemd-analyze security` — varios servicios aparecen como `UNSAFE` con puntuación por encima de 9.0. Me centro en `fail2ban.service`, que acabo de poner a trabajar y que por tanto merece estar bien aislado del resto del sistema:

```ini
PrivateNetwork=yes
ProtectKernelLogs=yes
ReadOnlyDirectories=/var
PrivateTmp=yes
```

Consigo bajar la puntuación de exposición por debajo de 5.0.

![Score de hardening systemd](img/15-systemd-hardening-score.png)

---

## Fase 10 — mod_evasive contra fuerza bruta y DoS HTTP

Esto ataca directamente el patrón de comportamiento que usé en el Caso 01 con `ffuf`, `dirb` y `gobuster`: ráfagas de peticiones HTTP contra el mismo host en poco tiempo. Instalo `libapache2-mod-evasive` y lo configuro en `security.conf`:

```apache
DOSHashTableSize 3097
DOSPageCount 5
DOSSiteCount 10
DOSPageInterval 1
DOSSiteInterval 1
DOSBlockingPeriod 10
```

Para probarlo, lanzo un benchmark agresivo desde `audit` con la herramienta `ab`:

```bash
ab -n 5000 -c 20 http://10.10.10.10/index.php
```

![Test de carga con ab](img/16-test-ab-benchmark.png)

El log de Apache confirma el bloqueo (`client denied by server configuration`):

![mod_evasive bloqueando](img/17-mod-evasive-bloqueo.png)

> 🔵 **Contexto directo:** exactamente el tipo de escaneo agresivo de directorios y parámetros (`ffuf`, `dirb`, `gobuster`) que usé para encontrar el LFI en la Fase 4-5 del Caso 01 ahora dispara este bloqueo automático.

---

## Fase 11 — IDS con Suricata: reglas personalizadas

Instalo Suricata y creo un fichero de reglas propio (`custom-usuariouoc.rules`, referenciado en `suricata.yaml`) con tres reglas diseñadas específicamente contra las herramientas que usé en el Caso 01:

**1. Detectar escaneo de puertos con Nmap** (por umbral de paquetes SYN):
```
alert tcp 10.10.10.50 any -> 10.10.10.10 any (msg:"Posible escaneo de puertos TCP detectado"; flags:S; threshold:type both, track by_src, count 20, seconds 10; sid:1000002; rev:1;)
```

**2. Bloquear fuerza bruta/DoS HTTP** (patrón tipo `ab`):
```
drop tcp 10.10.10.50 any -> 10.10.10.10 any (msg:"Posible ataque Brute Force/DoS HTTP detectado"; threshold:type both, track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```

**3. Rechazar enumeración de directorios con gobuster**:
```
reject tcp 10.10.10.1 any -> 10.10.10.10 any (msg:"Intento de descubrimiento de directorios gobuster"; threshold:type both, track by_src, count 20, seconds 10; sid:1000003; rev:1;)
```

![Reglas Suricata](img/18-suricata-reglas-custom.png)

Verifico las tres disparando cada herramienta desde su origen correspondiente mientras superviso `/var/log/suricata/fast.log` en tiempo real.

> 🔵 **Contexto directo:** estas tres reglas cubren, literalmente, el `nmap -p-` de la Fase 1, y las herramientas de fuzzing/enumeración de las Fases 4-5 del Caso 01.

---

## Fase 12 — Escaneo y gestión de vulnerabilidades (CVE)

Con Nmap y la categoría de scripts `vuln`, escaneo el software instalado en busca de CVEs conocidos:

```bash
nmap -A -p- --script vuln 10.10.10.10
```

El resultado confirma lo que ya sospechaba desde el reconocimiento del Caso 01: Apache 2.4.52 tiene vulnerabilidades críticas publicadas — **CVE-2022-31813** (CVSS 9.8) y **CVE-2024-38475** (CVSS 9.1).

![Escaneo de vulnerabilidades](img/19-nmap-vuln-scan.png)

Intento resolverlo de la forma estándar (`apt update && apt upgrade`), pero Apache no se actualiza — no está disponible en los repositorios estándar del sistema en una versión parcheada. Sopeso las dos alternativas (repositorio externo de terceros, con el riesgo de confianza que implica, o compilar desde fuente) y opto por la vía del repositorio externo, la más viable sin herramientas de compilación instaladas.

![Intento de actualización de Apache](img/20-apache-intento-actualizacion.png)

> 🔵 **Contexto directo:** estos son los CVEs reales del mismo Apache 2.4.52 que identifiqué por banner grabbing en la primerísima fase del Caso 01 — cerrar este hallazgo es la otra mitad de la ecuación además de ocultar la versión.

---

## Fase 13 — Ocultar la versión de Apache

Cerrando el círculo con el reconocimiento del Caso 01: en `security.conf` configuro las directivas para que Apache no revele su versión ni en cabeceras HTTP ni en páginas de error generadas:

```apache
ServerTokens Prod
ServerSignature Off
```

Confirmo con un nuevo escaneo Nmap que la versión ya no aparece en la respuesta del servicio.

![Apache sin banner de versión](img/21-apache-banner-oculto.png)

> 🔵 **Contexto directo:** esto es el cierre exacto del primer paso del Caso 01 (`nmap -sV -O 10.10.10.10`, Fase 1) — la fuga de información que permitió identificar la versión exacta de Apache y buscar sus CVEs.

---

## Fase 14 — Captura de tráfico con tcpdump y Wireshark

Para tener capacidad de análisis forense ante incidentes futuros, instalo `tcpdump` en el contenedor web y capturo el tráfico del puerto SSH mientras se produce una conexión real desde `audit`:

```bash
sudo tcpdump -i any port 40022 -w ssh_capture.pcap
```

Transfiero el `.pcap` a la MV Kali y lo analizo en Wireshark, localizando la trama de origen `audit` → destino `web` y confirmando los puertos TCP de origen y destino de la conexión.

![Análisis en Wireshark](img/22-wireshark-analisis.png)
![Paquete SSH identificado](img/23-wireshark-paquete-ssh.png)

---

## Fase 15 — Medida adicional: honeypot tarpit (Endlessh)

Como mejora propia más allá de lo pedido, despliego **Endlessh**, un tarpit de capa 7 para SSH. La idea: en vez de solo bloquear bots de fuerza bruta, hacerles perder el tiempo activamente. Endlessh acepta la conexión y envía una cabecera SSH interminable, byte a byte, con retraso — el atacante (o su script automatizado) queda esperando en un puerto que "parece" abierto pero nunca responde de verdad, consumiendo prácticamente nada de RAM en el lado defensor.

```bash
sudo apt install endlessh -y
```

Configuración en `/etc/endlessh/config`:
```
Port 40012
Delay 10000
MaxLineLength 32
LogLevel 1
BindFamily 4
```

![Honeypot Endlessh funcionando](img/24-honeypot-endlessh.png)

> 🔵 **Por qué esta y no otra:** frente a un firewall que solo bloquea, un tarpit **cuesta recursos al atacante**, no solo al defensor — y engaña a escáneres automatizados (como el propio Nmap del Caso 01) haciéndoles creer que el puerto está abierto pero "lento", perdiendo tiempo de escaneo real.

---

## Reflexión general

Este caso solo tiene sentido leído junto al [Caso 01](../01-hospital-esperanza-libre/): es la misma infraestructura, pero cambiando el objetivo de "romperla" a "que no se pueda volver a romper de la misma manera". Lo interesante es que casi cada control aquí tiene una línea directa a un paso concreto del ataque — no es hardening genérico de checklist, es hardening dirigido contra un adversario conocido y su comportamiento real. Esa es, para mí, la diferencia entre securizar "por si acaso" y securizar con criterio: primero entender cómo se rompe algo, después decidir con precisión qué reforzar.

---

## Tabla de correspondencia: ataque (Caso 01) → defensa (Caso 02)

| Técnica de ataque (Caso 01) | Contramedida (Caso 02) |
|---|---|
| `nmap -sV -O` — fingerprinting de Apache | ServerTokens Prod + ServerSignature Off |
| `dnsenum` — enumeración de subdominios / versión BIND expuesta | `version "none"` en BIND |
| SMTP open relay / banner expuesto | Banner de Postfix modificado |
| Hydra — fuerza bruta SSH sobre contraseña | Autenticación por clave pública + fail2ban |
| Acceso SSH sin restricción de origen/grupo | AllowGroups + hardening de sshd_config |
| `ffuf` / `dirb` / `gobuster` — fuzzing agresivo | mod_evasive + reglas Suricata |
| `nmap -p-` — escaneo de puertos | Regla Suricata de detección de escaneo |
| CVEs no parcheados en Apache 2.4.52 | Escaneo de vulnerabilidades + intento de actualización |
| Sin visibilidad de tráfico ni logs | journalctl, inotify, tcpdump/Wireshark |
| — | Honeypot Endlessh (medida proactiva adicional) |

## Herramientas utilizadas
`lynis` `openssh` `fail2ban` `nftables/iptables-nft` `systemd-analyze` `mod_evasive` `apache2-utils (ab)` `suricata` `nmap --script vuln` `tcpdump` `wireshark` `inotify` `endlessh`
