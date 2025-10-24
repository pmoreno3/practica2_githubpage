# Exemples de taules i codi

## 1) Taules
### Exemple: Sistemas operativos actuales

| Sistema operativo         | Versión                | Fecha de lanzamiento        | Clasificación |
|-----------------------|------------------------|:-------------------:|--------------:|
| Windows                   | Windows 11              | 5 octubre 2021          | Windows       |
| macOS                     | macOS “Tahoe”       | 15 septiembre 2025        | macOS         |
| Ubuntu (Linux)            | Ubuntu 24.04 LTS        | 25 abril 2024     | Linux         |
| Fedora (Linux)            | Fedora 42               | 15 abril 2025       | Linux         |

## 2) Codi
### Exemple: IP estàtica a un Ubuntu server 24.04
- Accés al fitxer amb `sudo nano /etc/netplan/50-cloud-init.yaml`
- Posarem aquest codi:
```
network:
    version: 2
    renderer: networkd
    ethernets:
        enp3s0:
            addresses:
                - 192.168.1.10/24
            nameservers:
                search: [mydomain, otherdomain]
                addresses: [8.8.8.8, 8.8.4.4]
            routes:
                - to: default
                  via: 192.168.1.1
```
- Activarem la nova configuració: `sudo netplan apply`.
- Comprovam la nova ip i la màscara amb `ip -c a`.
- Comprovam la porta d'enllaç amb `ip route`.
- Comprovam les DNSs amb `resolvectl status`.