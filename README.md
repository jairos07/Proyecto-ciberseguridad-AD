#  AD Attack Lab — Active Directory Red Team Lab

> **Laboratorio de ciberseguridad ofensiva sobre Proxmox para practicar y documentar ataques reales contra Active Directory.**

![For Educational Purposes Only](https://img.shields.io/badge/⚠%20For-Educational%20Purposes%20Only-red)
![Platform](https://img.shields.io/badge/Platform-Proxmox%209.1-orange)
![OS](https://img.shields.io/badge/Attacker-Kali%20Linux%202025-blue)
![Domain](https://img.shields.io/badge/Target-Windows%20Server%202022-blue)

---

##  Descripción

Este repositorio documenta la construcción completa de un laboratorio de Active Directory vulnerable, montado sobre Proxmox, y la ejecución de una cadena de ataque real de Red Team desde reconocimiento hasta **Domain Admin comprometido**.

El objetivo es demostrar conocimiento técnico ofensivo real con herramientas y scripts propios, no solo ejecutar herramientas de terceros sin entender qué ocurre por debajo.

---

## Arquitectura del laboratorio

```
┌─────────────────────────────────────────────┐
│              PROXMOX 9.1.6                  │
│                                             │
│  ┌──────────────┐    ┌──────────────────┐   │
│  │   DC01       │    │     WS01 (PC-01) │   │
│  │ Win Server   │    │   Windows 10 Pro │   │
│  │    2022      │    │  192.168.100.20  │   │
│  │192.168.100.10│    └──────────────────┘   │
│  └──────────────┘                           │
│         │                    │              │
│         └────────┬───────────┘              │
│                  │ vmbr1 (Red interna)      │
│                  │ 192.168.100.0/24         │
│         ┌────────┴──────────┐               │
│         │   KALI (302)      │               │
│         │  Kali Linux 2025  │               │
│         │  192.168.100.30   │               │
│         │  + vmbr0 (NAT)    │               │
│         └───────────────────┘               │
└─────────────────────────────────────────────┘
```

| VM | OS | Rol | IP | RAM |
|---|---|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller (lab.local) | 192.168.100.10 | 4 GB |
| WS01 (PC-01) | Windows 10 Pro | Workstation víctima | 192.168.100.20 | 4 GB |
| KALI | Kali Linux 2025 | Máquina atacante | 192.168.100.30 | 4 GB |

---

##  Cadena de ataque ejecutada

| # | Técnica | Herramienta | Resultado |
|---|---|---|---|
| 1 | Password Spraying | Kerbrute + script propio | `john.doe:Password1` ✅ |
| 2 | AS-REP Roasting | Impacket + Hashcat | `noauth.user:Noauth123` ✅ |
| 3 | Kerberoasting | Impacket + Hashcat | `svc_sql:Service2026!` ✅ |
| 4 | SecretsDump | Impacket | Todos los hashes NTLM del dominio ✅ |
| 5 | Pass-the-Hash | CrackMapExec | `administrator` → **Pwn3d!** ✅ |
| 6 | DCSync | Impacket | Hash `krbtgt` obtenido ✅ |

---



---

##  Requisitos para reproducir el lab

### Hardware mínimo (servidor Proxmox)
- CPU: 4 cores (recomendado 6+)
- RAM: 16 GB mínimo (12 GB para las 3 VMs + overhead Proxmox)
- Disco: 200 GB libres

### ISOs necesarias (todas gratuitas)
- [Windows Server 2022 Evaluation](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022) — 180 días gratis
- [Windows 10 Pro Evaluation](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise)
- [Kali Linux 2025](https://www.kali.org/get-kali/)

### Herramientas (todas en Kali)
```bash
sudo apt install -y bloodhound neo4j crackmapexec
sudo pip3 install impacket bloodhound --break-system-packages
wget https://github.com/ropnop/kerbrute/releases/latest/download/kerbrute_linux_amd64
chmod +x kerbrute_linux_amd64 && sudo mv kerbrute_linux_amd64 /usr/local/bin/kerbrute
```

---

##  Disclaimer

**Este laboratorio es exclusivamente para uso educativo en entornos propios y controlados.**

Aplicar cualquiera de estas técnicas en sistemas ajenos sin autorización escrita explícita es ilegal. El autor no se responsabiliza del uso indebido de este contenido.

---

##  Autor

Proyecto desarrollado como parte de un portfolio de ciberseguridad ofensiva.
Montado sobre Proxmox con VMs propias. Todos los ataques ejecutados en entorno aislado.
