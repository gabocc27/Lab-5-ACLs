# Lab 5: Listas de control de acceso (ACL) en Packet Tracer

🇬🇧 [Read in English](README.md)

## Objetivo
Usar ACL estándar y extendidas en un router Cisco para controlar qué tráfico llega a un servidor web, y comprobar el resultado con `show access-lists` y el modo Simulation de Packet Tracer.

## Topología
| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| R1 (2911) | Gi0/0 (LAN 10) | 192.168.10.1/24 |
| R1 (2911) | Gi0/1 (LAN 20) | 192.168.20.1/24 |
| PC1 | NIC | 192.168.10.10 (gw 192.168.10.1) |
| PC2 | NIC | 192.168.10.11 (gw 192.168.10.1) |
| PC3 | NIC | 192.168.20.10 (gw 192.168.20.1) |
| Servidor web | NIC (HTTP activo) | 192.168.20.100 (gw 192.168.20.1) |

La LAN 10 se conecta por SW1 y la LAN 20 por SW2.

## Objetivos
1. Bloquear a PC2 el acceso a la LAN 20 (ACL estándar).
2. Permitir que la LAN 10 llegue al servidor por HTTP, pero bloquear ICMP (ping) hacia él (ACL extendida).

## Configuración en R1

### ACL estándar (solo IP de origen), cerca del destino
```
access-list 10 deny host 192.168.10.11
access-list 10 permit 192.168.10.0 0.0.0.255
interface gigabitEthernet0/1
 ip access-group 10 out
```

### ACL extendida (protocolo, origen, destino, puerto), cerca del origen
```
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
access-list 100 deny icmp 192.168.10.0 0.0.0.255 host 192.168.20.100
access-list 100 permit ip any any
interface gigabitEthernet0/0
 ip access-group 100 in
```

## Resultados
| Prueba | Antes de las ACL | Después de las ACL |
|---|---|---|
| PC2 → servidor (ping y web) | Funciona | Bloqueado por ACL 10 |
| PC1 → servidor (página web) | Funciona | Funciona (permit tcp eq 80) |
| PC1 → servidor (ping) | Funciona | Bloqueado por ACL 100 (ICMP) |
| PC1 → router (ping) | Funciona | Funciona (permit ip any any) |

### Evidencia
| Captura | Qué muestra |
|---|---|
| `screenshots/show-access-lists.png` | Contadores de coincidencias de ambas ACL |
| `screenshots/pc2-blocked-standard.png` | PC2 bloqueado por la ACL estándar |
| `screenshots/pc1-ping-ok.png` | PC1 mantiene el acceso |
| `screenshots/web-page-open.png` | La página web abre desde PC1 |
| `screenshots/acl-layer3-denied.png` | Simulación: ping denegado por `deny icmp` en Gi0/0 |
| `screenshots/acl-http-permitted.png` | Simulación: HTTP permitido por `permit tcp ... eq www` |

## Qué aprendí
- Las ACL se evalúan **de arriba hacia abajo**; manda la primera coincidencia y al final hay un **deny implícito**. Por eso `permit ip any any` va al final.
- Las ACL **estándar** filtran solo por IP de origen, así que van cerca del destino. Las **extendidas** filtran por protocolo, direcciones y puerto, así que van cerca del origen.
- La máscara wildcard es la inversa de la máscara de subred (`0.0.0.255` equivale a un /24).
- Los contadores de `show access-lists` demuestran qué regla coincidió.
- En modo Simulation, el router genera un mensaje ICMP "Administratively Prohibited" cuando deniega un ping, y el paquete descartado muestra *Out Layers* vacío.
- Las direcciones IP se mantienen de extremo a extremo, mientras que las MAC se reescriben en cada salto.

## Archivos
- `lab5-acls.pkt`: archivo de Packet Tracer con ambas ACL aplicadas.
