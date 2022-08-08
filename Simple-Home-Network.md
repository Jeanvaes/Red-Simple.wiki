# SIMPLE NETWORK AT JUANITA'S HOME
## Objetivo
Se busca que por medio de una red, la familia de Juanita y ella puedan acceder a una red y también llegar al servidor cisco.com, ubicado en una parte lejana de la casa, utilizando el software Packet Tracer.

## Desarrollo
### Disposición
Se creó una red a la que se conectan 8 dispositivos de Packet Tracer los cuales son:
- 2 Computadores de escritorio conectados a través de cable de cobre directo
- 1 Laptop conectada de manera inalámbrica
- 1 Smartphone conectado de manera inalámbrica
- 1 Cable Modem
- 1 Wireless Router
- 1 Nube de Internet
- 1 servidor

Los 2 computadores de escritorio, un smartphone y una laptop se encuentran conectados a un router inalámbrico, el cual a su vez está conectado a un cable modem mediante, el modem se encuentra conectado a la nube que representa al internet, a la cual se encuentra conectado el servidor de **cisco.com** mediante un cable de cobre directo. Lo mencionado anteriormente representa una red simple con el objetivo de conectarse y acceder al servicio de un servidor.

### Cableado
En la topología lógica: 

- El "Escritorio Sala" se encuentra conectado de su puerto FastEthernet0 al puerto Ethernet 1 del router, esta conexión se hizo a través de un cable directo de cobre.

- El "Escritorio Habitación" esta conectado de su puerto FastEthernet0 al puerto Ethernet 2 del router, y se conecto por medio de un cable directo de cobre.

- El "Portátil" esta conectado por medio de su puerto Wireless0 al puerto Wireless, estos son los puertos activos en cada dispositivo, esta conexión se hace vía Wireless.

- El "IPhone" esta conectado de su Wireless0 al Wireless del router, esta conexión es por medio de la tecnología WIFI.

- El Cable modem esta comunicándose al router por medio de su puerto Port1 el cual se conecta al puerto Internet del router, la conexión se hizo a través de un cable directo de cobre.
- El cable modem conecta su puerto Port0 coaxial al puerto Coaxial7 de la nube de internet, esta conexión se hace por medio de un cable coaxial.

- La "nube de internet" tiene activo su puerto Ethernet6 el cual se conecta con el puerto FastEthernet0 del servidor cisco.com.

### Modo Físico
En el modo físico se puede observar la ubicación real de los dispositivos en la casa de Juanita, también se observa una forma de cableado de la red en la casa física, de igual manera, por medio de una función de Packet Tracer se puede ver el rango de señal radioeléctrica del router ubicado en la sala para conexiones Wireless.


### Tipos de Red
En la casa de Juanita se implementa una red LAN (Local Area Network) la cual se conecta al internet por medio del cable modem y al otro lado tenemos una red LAN con el servidor **cisco.com**

### Topología de Red
La topología conformada por los 2 computadores de escritorio, laptop, smartphone y router se puede describir como una topología de estrella, ya que estos 4 dispositivos terminales están conectados a un router inalámbrico simulando el centro de la estrella.


## Configuración de Servicios
#### Router
Como primera configuración se asignó una dirección IPv4 estática al router la cual es **192.168.0.1**, con una Subnet Mask **255.255.255.0**.

Para facilitar el asignamiento de direcciones IP a los dispositivos conectados dentro de la red local, se configuró el router para asignar estas direcciones mediante el protocolo DHCP, el cual en este caso cuenta con capacidad de albergar 50 usuarios conectado con un rango de **192.168.0.99-148**. Además de esto, se le asignó una dirección IP al servidor DNS el cual contiene la URL de la página web **cisco.com** para facilitar el acceso a la página desde los dispositivos cuya dirección es **200.55.120.120**.

Finalmente se configuró el nombre de la red Wireles o SSID a la cual se conectaron el smartphone y la laptop.

#### Servidor
El servidor, encargado de almacenar la información que se encuentra en la página, está configurado con una dirección IP estática, que es la misma IPv4 del servidor DNS que se digito en el router la cual es **200.55.120.120**; luego se digitó una Subnet Mask, una Default Gateway y, finalmente, se prosiguió con el servicio DNS en el cual se registró la pagina **cisco.com** en la IP **200.55.120.120**.



#### Dispositivos
Los dispositivos que se encuentran dentro del hogar están configurados según su tipo de conexión. Los computadores de escritorio que están conectados por cable no necesitaron de ninguna configuración distinta de obtener su IPv4 por medio del servidor DHCP del router, mientras que los dispositivos inalámbricos los cuales son la laptop y el smartphone, establecieron su conexión en una interfaz la cual detecta la señal del router y muestra su SSID para identificarlo, y también pidieron su IPv4 por medio del servidor DHCP.

En el caso de la laptop fue necesario instalarle una tarjeta de red o NIC para poder conectarse de forma inalámbrica, ya que por defecto viene diseñada para conectarse mediante cable de cobre directo. El proceso fue apagar la laptop, quitar el modulo de conexión guiada y cambiarlo por el **WPC300N** para conexiones Wireless. 

## Referencias
[1] “Simple Network - Getting Started with cisco Packet Tracer” www.cisco.com.

## Desafíos
Unos de los desafíos encontrados en la elaboración de la red, fue que en la configuración del servidor DNS en el router tenia una IP obtenida de modo estática, que tocaba colocarla como IPv4 del servidor en donde estaba montada la pagina web. Luego nos dimos cuenta que esa IP en el router es la IP de un servidor que esta en otro lugar..

## Conclusiones
Se elaboró una red la cual permite acceder a una página web desde cuatro dispositivos finales que se encuentran en un hogar. Para esto se empleó el software Packet Tracer donde se hizo el diseño de la red. Dentro de la configuración se implementaron protocolos vitales para la conexión como lo DHCP, DNS, etc. Por ultimo también se implemento un cableado apropiado para cada dispositivo.