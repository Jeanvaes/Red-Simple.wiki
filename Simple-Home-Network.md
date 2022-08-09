# Simple Network at Juanita's Home

## Introducción

Se elaboró una red la cual permite acceder a una página web desde cuatro dispositivos finales que se encuentran en un hogar. Para esto se empleó el software Packet Tracer de Cisco donde se hizo el diseño de la red. Dentro de la configuración se implementaron protocolos vitales para la conexión como lo son DHCP, DNS, IP. Por ultimo también se implemento un cableado apropiado para cada dispositivo.

## Objetivo
Se busca que por medio de una red, la familia de Juanita y ella puedan acceder a una red y también llegar al servidor cisco.com, ubicado en una parte lejana de la casa, utilizando el software Packet Tracer.

## Desarrollo
### Disposición
Se creó una red a la que se conectan 8 dispositivos de Packet Tracer los cuales son:
- 2 Computadores de escritorio conectados de manera guiada.

![pc sala](https://user-images.githubusercontent.com/99001433/183514968-c03cc2b0-1f96-4c46-8961-35f81a757cdd.png)
![pc habitacion](https://user-images.githubusercontent.com/99001433/183515035-41adf0f1-1d89-4e55-8576-5e23e3d402ad.png)

- 1 Laptop. 

![laptop](https://user-images.githubusercontent.com/99001433/183515127-91ff13a5-9359-4634-b60a-b34416b15177.png)

- 1 Smartphone.

![phone](https://user-images.githubusercontent.com/99001433/183515143-22e2f1a8-21ec-4b6a-b572-8559d4ad96b2.png)

- 1 Cable Modem.

![modem](https://user-images.githubusercontent.com/99001433/183515180-b64c260b-3a76-406d-8974-003ff5ec0f3b.png)

- 1 Wireless Router.

![router](https://user-images.githubusercontent.com/99001433/183515221-fad97d37-109c-4d9a-a67e-b5283f49658b.png)

- 1 Nube de Internet.

![nube](https://user-images.githubusercontent.com/99001433/183515248-d633fcbe-fa89-44ab-8556-b19ac19749c3.png)

- 1 servidor.

![server](https://user-images.githubusercontent.com/99001433/183515270-84b0e3ff-04d4-46ec-9cac-dd1266de0894.png)

Los 2 computadores de escritorio, un smartphone y una laptop se encuentran conectados a un router inalámbrico, el cual a su vez está conectado a un cable modem, el modem se encuentra conectado(por medio de un cable coaxial) a la nube que representa el internet, a la cual se encuentra conectado el servidor de **cisco.com** mediante un cable de cobre directo. Lo mencionado anteriormente representa una red simple con el objetivo de conectarse y acceder al servicio de un servidor.

### Cableado
En la topología lógica: 

- El "Escritorio Sala" se encuentra conectado de su puerto FastEthernet0 al puerto Ethernet 1 del router, esta conexión se hizo a través de un cable directo de cobre.

- El "Escritorio Habitación" esta conectado de su puerto FastEthernet0 al puerto Ethernet 2 del router, y se conecto por medio de un cable directo de cobre.

- El "Portátil" esta conectado por medio de su puerto Wireless0 al puerto Wireless del router, estos son los puertos activos en cada dispositivo, esta conexión se hace vía Wireless.

- El "IPhone" esta conectado de su Wireless0 al Wireless del router, esta conexión es por medio de la tecnología WIFI.

- El Cable modem esta comunicándose al router por medio de su puerto Port1 el cual se conecta al puerto Internet del router, la conexión se hizo a través de un cable directo de cobre.
- El cable modem conecta su puerto Port0 coaxial al puerto Coaxial7 de la nube de internet, esta conexión se hace por medio de un cable coaxial.

- La "nube de internet" tiene activo su puerto Ethernet6 el cual se conecta con el puerto FastEthernet0 del servidor cisco.com.

![cable coaxial](https://user-images.githubusercontent.com/99001433/183515434-62883a9c-1b30-4f78-853c-25468fd329af.png)

- Cableado guiado por cable coaxial.

![cable cobre](https://user-images.githubusercontent.com/99001433/183515436-c5dc5252-a144-4948-90a6-8303970a5a87.png)

- Cableado guiado por cable de cobre directo .

![image](https://user-images.githubusercontent.com/93943264/183536669-aa3737ed-d04f-4afc-86dd-852ddb5cb0d6.png)

- Cableado no guiado Wireless. 

### Modo Físico
En el modo físico se puede observar la ubicación real de los dispositivos en la casa de Juanita, también se observa una forma de cableado de la red en la casa física, de igual manera, por medio de una función de Packet Tracer se puede ver el rango de señal radioeléctrica del router ubicado en la sala para conexiones Wireless.

![fisica casa](https://user-images.githubusercontent.com/99001433/183515544-61812ef6-6397-4b68-a449-a301499f8938.png)

### Tipos de Red
En la casa de Juanita se implementa una red LAN (Local Area Network) la cual se conecta al internet por medio del cable modem y al otro lado tenemos una red LAN con el servidor **cisco.com**.

### Topología de Red
La topología conformada por los 2 computadores de escritorio, laptop, smartphone y router se puede describir como una topología de estrella, ya que estos 4 dispositivos finales están conectados a un router inalámbrico simulando el centro de la estrella.

![topologia](https://user-images.githubusercontent.com/99001433/183515586-f4cba43a-b5ca-4ab3-a7e3-2053bb81394a.png)

## Configuración de Servicios
### Router
Como primera configuración se asignó una dirección IPv4 estática al router la cual es **192.168.0.1**, con una Subnet Mask **255.255.255.0**.

Para facilitar el asignamiento de direcciones IP a los dispositivos conectados dentro de la red local, se configuró el router para asignar estas direcciones mediante el protocolo DHCP, el cual en este caso cuenta con capacidad de albergar 50 usuarios conectados con un rango de **192.168.0.99-148**. Además de esto, se le asignó una dirección IP al servidor DNS el cual contiene la URL de la página web **cisco.com** para facilitar el acceso a la página desde los dispositivos. La dirección de la pagina es **200.55.120.120**.

![router network setup](https://user-images.githubusercontent.com/99001433/183515781-53c4494c-9c71-4c5c-9121-530f6d6a15b5.png)

Finalmente se configuró el nombre de la red Wireles o SSID a la cual se conectaron el smartphone y la laptop.

![router wireless settings](https://user-images.githubusercontent.com/99001433/183515810-219e4b5c-2a64-4bc1-a047-a2c171574124.png)

### Servidor
El servidor, encargado de almacenar la información que se encuentra en la página, está configurado con una dirección IP estática, que es la misma IPv4 del servidor DNS que se digito en el router la cual es **200.55.120.120**; luego se digitó una Subnet Mask, una Default Gateway y, finalmente, se prosiguió con el servicio DNS en el cual se registró la pagina **cisco.com** en la IP **200.55.120.120**. Con respecto al servicio DHCP del servidor **cisco.com**, se configuró en una interfaz similar a la que dispone el Wireless router, con capacidad máxima de 50 usuarios conectados simultáneamente.

![server DNS](https://user-images.githubusercontent.com/99001433/183515834-e3657f3e-6211-4b6e-ace9-bb6e79c31c5a.png)

### Dispositivos
Los dispositivos que se encuentran dentro del hogar están configurados según su tipo de conexión. Los computadores de escritorio que están conectados por cable no necesitaron de ninguna configuración distinta de obtener su IPv4 por medio del servidor DHCP del router, mientras que los dispositivos inalámbricos los cuales son la laptop y el smartphone, establecieron su conexión en una interfaz la cual detecta la señal del router y muestra su SSID para identificarlo, y también pidieron su IPv4 por medio del servidor DHCP.

![pc ip](https://user-images.githubusercontent.com/99001433/183515910-08b14931-2896-42bb-937e-9420cd591f81.png)

En el caso de la laptop fue necesario instalarle una tarjeta de red o NIC para poder conectarse de forma inalámbrica, ya que por defecto viene diseñada para conectarse mediante cable de cobre directo. El proceso fue apagar la laptop, quitar el modulo de conexión guiada y cambiarlo por el **WPC300N** para conexiones Wireless. 

## Referencias Bibliográficas
[1] «Simple Network - Getting Started with cisco Packet Tracer» www.cisco.com.

[2] «Apartamentos 2 habitaciones 3D - Post 9», Planos y Casas Esp. https://planosycasasesp.blogspot.com/2019/05/apartamentos-2-habitaciones-3d.html.

## Desafíos
Comprender con totalidad la información relacionada a la configuración de las conexiones entre dispositivos, teniendo en cuenta el tipo de conexión óptimo en cada caso y los puertos de cada dispositivo a los que han de ser conectados, considerando los precios de instalación en el modo físico del cableado estructurado aplicados a la vida real.

## Conclusiones
Según los resultados obtenidos con este laboratorio, concluimos que con el software Packet Tracer de Cisco es posible diseñar redes que se asemejen a la infraestructura la cual podemos encontrar en la vida real, haciendo uso de las herramientas otorgadas por el programa el cual permite realizar estas simulaciones de manera óptima.

Para conectarse a un servidor se necesita de tres protocolos muy importantes como lo son el DHCP, IP y DNS, los cuales ayudan a mayor eficiencia de conexiones. Gracias a que esto se ha estandarizado, permite que cualquier persona en el mundo pueda implementar este diseño de red para su uso, ya que como se mencionó, todo está normalizado por un grupo de entidades tecnológicas las cuales establecen los requerimientos necesarios para el uso de redes en campos laborales.