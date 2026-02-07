# Ataque Man in the middle - Address Resolution Protocol
Descripción: Script diseñado para realizar un envenenamiento de la tabla ARP de los dispositivos en el segmento de red. El atacante (Kali Linux) se posiciona entre el Router y la Víctima, haciendo creer a ambos que la dirección MAC del atacante es la de su contraparte.

--- REQUISITOS PARA USAR EL SCRIPT ---

1. topologia que tenga conexión de punto a punto
2. direccionamiento ip
3. version actualizada de python3 ( kali Linux )
4. version actualizada de Scapy ( kali Linux )
5. privilegios de root ( kali Linux )

Objetivo:

Interceptar el tráfico de red entre dos nodos.

Analizar paquetes en tránsito (sniffing) para capturar datos sensibles.

Uso:

- sudo python3 arp_mitm.py

configuración:

# VARIABLES A CONFIGURAR
target_ip = "ip de la victima"    # IP de la VPCS (Víctima)
gateway_ip = "la ip del router"   # IP del Router (Gateway)
interface = "tu interfaz"          # Tu interfaz de red

--- TOPOLOGIA ---

#use un router c3725 
#use un switch para establecer contacto
#use una vpcs para establecer contacto con la maquina de kali
#use una maquina kali para realizar el ataque

--- que no hice ---

no use vlans ya que no pude configurar el switch IOSvl2 ya que no encontré una forma. lo mismo que en el otro

--- DIRECCIONAMIENTO ---

mi matricula: 2024-1414

IP DEL ROUTER = 10.24.14.1
IP DE KALI LINUX = 10.24.14.2
IP DEL VPCS = 10.24.14.3

--- PARAMETROS USADOS ---

#CONFIGURACION DE KALI#

sudo ip addr add 10.24.14.2/24 dev eth0
sudo ip link set dev eth0 up
sudo ip route add default via 10.24.14.1

USE ESTOS COMANDOS PARA AGREGAR LA IP A LA ETH0 Y ASI ESTABLECER CONTACTO CON EL ROUTER Y LA VPCS.

#CONFIGURACION DEL VPCS#

ip 10.24.14.2 255.255.255.0 10.24.14.1

#Mitigación para el ataque de ARP#

Como ARP fue diseñado sin seguridad, la mitigación depende de que el Switch o el Router validen quién tiene qué IP.

Medidas Técnicas:

DHCP Snooping: El switch crea una base de datos vinculando direcciones MAC con las IPs asignadas por el servidor DHCP legítimo. Esto evita que un atacante invente su propia IP.

Dynamic ARP Inspection (DAI): Es la defensa definitiva. El switch verifica cada paquete ARP que pasa por él comparándolo con la base de datos de DHCP Snooping. Si la MAC de tu Kali no coincide con la IP que intentas suplantar, el switch descarta el paquete.


# Ejemplo básico en un switch

- Switch(config)# ip arp inspection vlan 1

Port Security: Limitar la cantidad de direcciones MAC permitidas por puerto. Si tu Kali intenta enviar paquetes con cientos de MACs falsas (como en el CDP Flood), el puerto se bloquea automáticamente.
