# Security Portfolio — Adrián Torrellas

<<<<<<< HEAD
Administrador de sistemas / IT en un centro educativo, en transición hacia seguridad ofensiva (Red Team). Este repositorio recoge auditorías y writeups técnicos realizados en entornos de laboratorio controlados (UOC y máquinas propias), documentando tanto el proceso de intrusión (Red Team) como el de defensa y hardening (Blue Team) sobre los mismos entornos.
=======

Este repositorio recoge auditorías y writeups técnicos realizados en entornos de laboratorio controlados (UOC y máquinas propias), documentando el proceso completo de intrusión: reconocimiento, explotación, post-explotación y pivoting.

>>>>>>> f59333e1d12ecf82b4c93dbcb0b663572cb2b344

Para contenido introductorio y divulgativo, ver el blog: [La Cara Oculta del Hacker](https://elprofesorkaz.github.io/lacaraocultadelhacker.github.io/).

---

## 🎯 Caso destacado: Casos espejo Hospital Esperanza Libre

**🔴 [01 — Ataque (Red Team)](casos/01-hospital-esperanza-libre/)**
Kill chain completa: LFI web → robo de credenciales SSH → escalada de privilegios → descubrimiento de red interna → pivoting vía túnel SSH → compromiso de segundo host (MySQL/SMB) → RCE y exfiltración de datos sensibles.

`Web Exploitation` `Credential Access` `Pivoting` `Post-Explotación`

**🔵 [02 — Defensa (Blue Team)](casos/02-hospital-esperanza-libre-blue-team/)**
Mismo entorno, ahora securizado: auditoría con Lynis, hardening SSH (claves públicas, fail2ban), firewall nftables, ocultación de banners, reglas IDS a medida en Suricata, gestión de CVEs y honeypot tarpit. Cada control mapeado explícitamente contra la técnica de ataque correspondiente del Caso 01.

`Hardening` `SSH Security` `Firewall` `IDS/IPS` `Threat Hunting`

---

## 📂 Todos los casos

| # | Caso | Rol | Técnicas clave |
|---|---|---|---|
| 01 | [Hospital Esperanza Libre — Ataque](casos/01-hospital-esperanza-libre/) | 🔴 Red Team | LFI, sudoers misconfig, pivoting, MySQL/SMB |
| 02 | [Hospital Esperanza Libre — Defensa](casos/02-hospital-esperanza-libre-blue-team/) | 🔵 Blue Team | Lynis, SSH hardening, fail2ban, nftables, Suricata, CVE management |
| 03 | [Auditoría de Hardening Linux + Windows Server](casos/03-hardening-ids-vulnerabilidades/) | 🔵 Blue Team | Snort, Nessus, Lynis, SSH hardening, Pass-the-Hash, LAPS |
| 04 | [Windows: Explotación, Bypass UAC y Evasión AMSI](casos/04-windows-explotacion-uac-amsi/) | 🔴 Red Team | Buffer overflow, Meterpreter, UAC bypass fileless, AMSI evasion |

*(se irán añadiendo más casos)*

---

## 🛠️ Stack técnico

**Reconocimiento:** nmap, dnsenum, dirb, gobuster, ffuf, searchsploit
**Explotación:** Metasploit, Hydra, mysqlbrute, LFI/RFI manual, buffer overflow
**Post-explotación:** John the Ripper, escalada de privilegios Linux/Windows, bypass de UAC/AMSI
**Movimiento lateral:** SSH tunneling, proxychains, SMB/SMBclient
**Defensa / Hardening:** Lynis, Snort, Nessus, fail2ban, nftables/iptables-nft, mod_evasive, Suricata, systemd-analyze
**Análisis:** tcpdump, Wireshark, journalctl, inotify
**Entornos:** Kali Linux, laboratorios aislados (VirtualBox, Docker, Red NAT)

## 📄 Formato de cada caso

Cada writeup sigue la misma estructura para que sea fácil de navegar:

`Contexto → Comando → Impacto → Mitigación` (Red Team) o `Contexto → Comando → Control → Por qué` (Blue Team), con un resumen en tabla al final y las herramientas usadas.
