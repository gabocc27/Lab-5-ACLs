# Lab 5: Listas de control de acceso (ACL) en Packet Tracer

🇬🇧 [Read in English](README.md)

## Objetivo
Usar ACL estándar y extendidas en un router Cisco para controlar qué tráfico llega a un servidor web, y comprobar el resultado con `show access-lists` y el modo Simulation de Packet Tracer.

## Topología
<img src="topology.png" alt="Topología del Lab 5" width="800">

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| R1 (2911) | Gi0/0 (LAN 10) | 192.168.10.1/24 |
| R1 (2911) | Gi0/1 (LAN 20) | 192.168.20.1/24 |
| PC1 | NIC | 192.168.10.10 (gw 192.168.10.1) |
| PC2 | NIC | 192.168.10.11 (gw 192.168.10.1) |
| PC3 | NIC | 192.168.20.10 (gw 192.168.20.1) |
| PC4 | NIC | 192.168.20.11 (gw 192.168.20.1) |
| Servidor web (HTTP activo) | NIC | 192.168.20.100 (gw 192.168.20.1) |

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

### 1. Antes de cualquier ACL: el tráfico llega al servidor
<img src="ping-before-acl.png" alt="Ping al servidor antes de las ACL" width="600">

### 2. ACL estándar: PC2 queda bloqueado y PC1 sigue funcionando
PC2 recibe `Destination host unreachable` desde R1 (192.168.10.1), no desde el servidor:

<img src="pc2-blocked-standard.png" alt="PC2 bloqueado por la ACL estándar" width="600">

PC1 sigue llegando al servidor:

<img src="pc1-ping-ok.png" alt="El ping de PC1 funciona" width="600">

### 3. ACL extendida: la web funciona y el ping se bloquea
La página web abre desde PC1:

<img src="web-page-open.png" alt="La página web abre desde PC1" width="700">

El ping al servidor falla:

<img src="pc1-ping-blocked-extended.png" alt="El ping de PC1 al servidor está bloqueado" width="600">

### 4. Verificación con `show access-lists`
Los contadores de coincidencias muestran qué reglas se aplicaron:

<img src="show-access-lists.png" alt="Salida de show access-lists" width="600">

### 5. Simulación en Packet Tracer: qué hace R1 con cada paquete
El ping coincide con `deny icmp` y se descarta:

<img src="acl-layer3-denied.png" alt="Ping denegado por la ACL 100 en Simulation" width="600">

La petición web coincide con `permit tcp ... eq www` y se reenvía:

<img src="acl-http-permitted.png" alt="HTTP permitido por la ACL 100 en Simulation" width="600">

## Qué aprendí
- Las ACL se evalúan **de arriba hacia abajo**; manda la primera coincidencia y al final hay un **deny implícito**. Por eso `permit ip any any` va al final.
- Las ACL **estándar** filtran solo por IP de origen, así que van cerca del destino. Las **extendidas** filtran por protocolo, direcciones y puerto, así que van cerca del origen.
- La máscara wildcard es la inversa de la máscara de subred (`0.0.0.255` equivale a un /24).
- Los contadores de `show access-lists` demuestran qué regla coincidió.
- Un ping bloqueado devuelve `Destination host unreachable` desde el router, no desde el servidor. Mirar quién manda la respuesta ayuda a ubicar el equipo que frena el tráfico.
- En modo Simulation, un paquete descartado muestra *Out Layers* vacío, y el router genera un mensaje ICMP "Administratively Prohibited".
- Las direcciones IP se mantienen de extremo a extremo, mientras que las MAC se reescriben en cada salto.

## Archivos
- [`Lab 5.pkt`](Lab%205.pkt): archivo de Packet Tracer de este laboratorio.
