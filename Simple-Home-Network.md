# Red simple en la casa de Juanita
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
En el modo lógico, los dos computadores de escritorio, nombrados distinto. "Escritorio Sala" se encuentra conectado de su puerto FastEthernet0 al puerto Ethernet 1, esta conexión se hizo a través de un cable directo de cobre.

### Configuración
#### Router
Para facilitar el asignamiento de direcciones IP a los dispositivos conectados dentro de la red local, se configuró el router para asignar estas direcciones mediante el protocolo DHCP, el cual en este caso cuenta con capacidad de albergar 50 usuarios conectados. Además de esto, se le asignó un DNS el cual contiene la URL de la página web **cisco.com** para facilitar el acceso a la página desde los dispositivos.
#### Servidor
El servidor, encargado de almacenar la información que se encuentra en la página, está configurado con una dirección IP estática y el mismo servidor DNS al cual está conectado el router
#### Dispositivos
Los dispositivos que se encuentran dentro del hogar están configurados según su tipo de conexión. Los computadores de escritorio que están conectados por cable no necesitaron de ninguna configuración para conectarse al router, mientras que los dispositivos inalámbricos los cuales son la laptop y el smartphone, establecieron su conexión en una interfaz la cual detecta la señal del router y muestra su SSID para identificarlo.<br>
En el caso de la laptop fue necesario instalarle una tarjeta de red o NIC para poder conectarse de forma inalámbrica, ya que por defecto viene diseñada para conectarse mediante cable de cobre directo.

## Referencias
[1] “1125 - CREAR UNA RED SIMPLE CON PACKET TRACER,” www.youtube.com. https://youtu.be/FA0D6bQjPg4 (accessed Aug. 07, 2022).

## Desafíos

## Conclusiones
Se elaboró una red la cual permite acceder a una página web desde cuatro dispositivos que se encuentran en un hogar. Para esto se empleó el software Packet Tracer donde se hizo el diseño de la red