# Security Portfolio — Adrián Torrellas

Administrador de sistemas / IT en un centro educativo, en transición hacia seguridad ofensiva (Red Team). Este repositorio recoge auditorías y writeups técnicos realizados en entornos de laboratorio controlados (UOC y máquinas propias), documentando el proceso completo de intrusión: reconocimiento, explotación, post-explotación y pivoting.

Para contenido introductorio y divulgativo, ver el blog: [La Cara Oculta del Hacker](https://elprofesorkaz.github.io/lacaraocultadelhacker.github.io/).

---

## 🎯 Caso destacado

**[01 — Hospital Esperanza Libre](casos/01-hospital-esperanza-libre/)**
Kill chain completa: LFI web → robo de credenciales SSH → escalada de privilegios → descubrimiento de red interna → pivoting vía túnel SSH → compromiso de segundo host (MySQL/SMB) → RCE y exfiltración de datos sensibles.

`Web Exploitation` `Credential Access` `Pivoting` `Post-Explotación`

---

## 📂 Todos los casos

| # | Caso | Técnicas clave |
|---|---|---|
| 01 | [Hospital Esperanza Libre](casos/01-hospital-esperanza-libre/) | LFI, sudoers misconfig, pivoting, MySQL/SMB |

*(se irán añadiendo más casos)*

---

## 🛠️ Stack técnico

**Reconocimiento:** nmap, dnsenum, dirb, gobuster, ffuf
**Explotación:** Metasploit, Hydra, mysqlbrute, LFI/RFI manual
**Post-explotación:** John the Ripper, escalada de privilegios Linux/Windows, bypass de UAC/AMSI
**Movimiento lateral:** SSH tunneling, proxychains, SMB/SMBclient
**Entornos:** Kali Linux, laboratorios aislados (VirtualBox, Red NAT)

## 📄 Formato de cada caso

Cada writeup sigue la misma estructura para que sea fácil de navegar:

`Contexto → Comando → Impacto → Mitigación`, con un resumen de kill chain en tabla al final y las herramientas usadas.
