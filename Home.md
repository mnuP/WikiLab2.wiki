# Laboratorio Redes y Comunicacion de Datos #2

***

## 1. Introduccion

Para esta prueba de laboratorio, se le pidió al grupo realizar de forma exitosa la configuración y simulación de una red LAN implementando una topologia dada, junto con su cableado estructurado. Para el desarrollo de este laboratorio, se utilizo un archivo de Cisco Packet Tracer de una actividad anteriormente realizada en el curso, que contenía una sala de redes simulada con su cableado estructurado realizado. Para ello, el grupo identificó junto con el documento prestado por el profesor, los pasos a seguir dentro de la sala de redes para completar satisfactoriamente la prueba de laboratorio.

***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez analizados los pendientes y estudiado los pasos a seguir, el grupo hizo uso de la herramienta Cisco Packet Tracer para visualizar la sala de redes, y poder trazar la ruta de trabajo dentro de Packer Tracer para realizar el laboratorio. La primera tarea consistio en identificar y organizar los dispositivos necesarios para el desarrollo del laboratorio. Los elementos de red utilizados se les daran dos grandes clasificasiones. Segun la capa a la que pertenecen (hablaremos mayormente de capa 2 y 3) ó segun si son dispositivos intermedios o terminales. Para los dispositivos terminales, usaremos seis PCs enumerados del 1 al 6 los cuales los la funte o destino de los mensajes y datos. Por otro lado, para los dispositivos intermedios usaremos tres switches y un router, modelos Switch CISCO Serie 2960 y Router Cisco 2811 respectivamente, siendo estos los dispositivos que se encargaran de permitir la comunicacion y el intercambio de informacion. En la Imagen 1 los dispositivos terminales (o hosts) se identifican con un circulo rojo, los intermedios con uno azul.

![Image1v](https://github.com/mnuP/WikiLab2/blob/main/DispositivosUT.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

Primeramente, se realizara un repaso de el cableado estructurado que ya se tenía preparado del laboratorio realizado anteriormente en el curso. Este cableado estructurado fue bastante sencillo de realizar, ya que inicialmente se hizo una conexión desde las PCs (Entrada FastEthernet) hasta cada montura de pared (Jack 3) y luego una conexión desde el “PunchDown 3” de la montura de pared hasta cualquiera de los PunchDown del Patch Panel B encontrado en el Rack 1, dentro del closet de cableado principal (ambas conexiones hechas con cable de cobre). Cabe resaltar que se buscó que las conexiones con los PunchDown del Patch Panel B siguieran una lógica o una secuencia para efectos de orden en el cableado, en este caso el numero de montura de pared "m" corresponde al numero de PunchDown "m" (numerado de derecha a izquierda empezando por 0 en el PatchPannel), en otras palabras, la montura numero 0 se conecta con el PunchDown numero 0 y asi sucesivamente. Finalmente, se realizo la interconexion entre racks utilizando los Patch Pannels de interconexion 1, 2, 3 y 4 (Correspondientes con el numero de rack). Para realizar la interconexion se realizaron conexiones en grupos de 8 PunchDowns siguiendo la Tabla 1.

![Tabla 1 ](https://github.com/mnuP/WikiLab2/blob/main/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposicion PunchDowns de PachPannels de Interconexion.


Finalmente, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado obteniendo la Imagen 1.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topologia

Para la construccion de la tolopogia en la sala de redes se siguio el diagrama brindado en la documentacion del laboratorio [1], este paso es sumamente rapido y facil ya que se contaba con la Sala de Redes previamente mencionada en el numeral 2.2 ya terminada, sin embargo debido a un error de escritura presentado en el diagrama se le tuvo que realizar una pequeña modificacion cambiando los puertos de conexion. Mas especificamente el error consistia en que todos los puertos a escepcion del puerto fa0/1 del router tenian un error en el numero, por lo tanto se reemplazo el numero erroneo "2" con el correcto "0" pasando de, por ejemplo, fa2/14 a fa0/14 (un puerto que si existe en el switch). 

***

## 3. Configuracion y Verificacion.

### 3.1 Configuracion basica

La configuracion basica de los dispostivos comienza por la asignacion de Direcciones IP, Mascaras de subred y puertas de enlace a los distintos PCs siguiendo la tabla de direccionamiento red LAN[1]. Ademas, se realiza su debida verificacion utilizando el comando "ipconfig /all" y comparando la asignacion realizada con los valores dados en la tabla[1].

![Image2](https://github.com/mnuP/WikiLab2/blob/main/ipconfigp1.png)
> Imagen 3 - Verificacion direccionamiento PC1.


Seguidamente se realizo el proceso de configuracion basica de los Switches y Routers que consiste en basicamente asignar el nombre, las claves de la consola, vty y el modo privilegiado y el mensaje del dia. En este caso, y en la configuracion avanzada, siempre utilizando al terminar el comando "copy running-config startup-config" para guardar los cambios[2].

### 3.2 Configuracion avanzada y creacion de VLANs

Para la configuracion avanzada se utilizaron la serie de pasos indicada en la lectura recomendada Swich Config[2]. Basicamente, consistio en la configuracion de los puertos asignando modo de acceso o modo troncal a cada puerto (segun la distribucion indicada en la tabla de asignaciones de VLANs[1]) utilizando los comandos "switchport mode access", "switchport mode trunck". 

Seguidamente se realizo la creacion de las diferentes VLANs y la asignacion de sus respectivos nombres (VLAN 30: Tecnologia, VLAN 15: Makteting, VLAN 10: Tesoreria) utilizando el comando "name _nombre_". Finalmente, se realizo la asignacion de puertos a cada una de las VLANs (nuevamente siguiendo la tabla de asiganciones), el proceso consiste en ingresar a la interface (puertos) utilizando el comando "interface range fa0/#-#" para luego asignar esa serie de puertos a la VLAN requerida utilizando el comando "switchport access VLAN #", este proceso se debe realizar con cada una de las VLANs. Cabe recalcar que para la asignacion de los puertos a la VLAN de gestion (en este caso VLAN 99) se utiliza ademas del ya mencionado "swichtport mode trunk" el "switchport trunk native VLAN 99". Finalmente, se realiza la configurion de la interfaz de gestion asignandole a la VLAN 99 la direccion IP y mascara de subred indicada en la tabla de direccionamiento[1].

Para realizar la verificacion de la configuracion avanzada y la creacion de las VLANs podemos utilizar diversos comandos. En este caso, para verificar la asignacion de puertos y creacion de VLANs utilizaremos "show vlan brief" (Imagen 4) y para la asignacion de IP y mascara de subred utilizaremos "show running-config" (Imagen 5). Cabe recalcar que utilizando el comando "show running-config" tambien podemos verificar la asignacion de puertos, sin embargo "show vlan brief" nos brinda un resumen mucho mas organizado[3]. 


![Image4](https://github.com/mnuP/WikiLab2/blob/main/show_vlan_brief.png)
> Imagen 4 - Verificacion VLANs switch.

![Image5](https://github.com/mnuP/WikiLab2/blob/main/show_running_config.png)
> Imagen 5 - Verificacion direccionamiento Switch.


Finalmente, la configuracion realizada para el router. Para esta, tambien se hizo uso de los pasos dados en la lectura recomendada "Switch - Basic configuration" los cuales consisten en crear y configurar las subinterfaces para las diferentes VLANs que hemos configurado previamente en los switches, para ello basta con acceder a la sub-interfaz utilizando el comando "interface fa0/0.#", ejecutar el comando "encapsulation dot1q #" (es importante recalcar que para la vlan de gestion "99" usaremos "native" al final del comando) y asignar la direccion IP y mascara de subred con el comando "ip address #.#.#.#  #.#.#.#" (en este caso esa será la puerta de enlace para los dispositivos de cada VLAN). 

Para este paso tambien podemos hacer una verificacion para validar y corroborar que los datos fueron asignados correctamente. Para esto, vasta con utilizar el comando "show runnin-config" obteniendo la Imagen 6, en la cual se puede observar que todo fue asignado correctamente.


![Image6](https://github.com/mnuP/WikiLab2/blob/main/show_runnning_router.png)
> Imagen 6 - Verificacion Sub-Interfaces Router.


### 3.4 Verificacion General 

Para realizar la verificacion final del funcionamiento general de la red LAN se realizaron pruebas de conectividad entre PCs de la misma VLAN (Imagen 7), PCs de distitas VLAN (Imagen 8) y de PCs con su puerta de enlace (Imagen 9). Para esto se utilizo el comando "ping", a continuacion se muestran algunas de las pruebas exitosas al usar este comando.

![Image7](https://github.com/mnuP/WikiLab2/blob/main/PingMVLAN.png)
> Imagen 7 - Ping PC1 a PC4 (Misma VLAN).

![Image8](https://github.com/mnuP/WikiLab2/blob/main/PingDVLAN.png)
> Imagen 8 - Ping PC1 a PC5 (Distinta VLAN).

![Image9](https://github.com/mnuP/WikiLab2/blob/main/PingDG.png)
> Imagen 9 - Ping PC1 a Puerta de Enlace.

***
## 4. Respuesta a las preguntas y Protocolos Identificados

Las respuestas a la preguntas que aparecen en el documento guia han sido respondidas y documentadas a lo largo de esta WIKI. Sin embargo, esta seccion busca sintetizar de forma organizada las respuestas a estas preguntas.

¿Qué comando TCP/IP debe utilizar (Para verificar la asignacion de direcciones IP en cada una de las interfaces NIC de los PCs)? 
- Para ello se utilizo el comando "ipconfig /all" (Imagen 3).

¿Qué  comando  CISCO  debe utilizar (Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs)? 
- Se utilizo el comando "show vlan brief" (Imagen 4).

Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? 
- Se utilizo el comando "Ping" (Imagen 7).

¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 
- Si tienen conectividad (Imagen 9). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Swiches junto a sus puertos troncales y de acceso (numeral 3.2).

¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?
- Si tienen conectividad (Imagen 8). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Swiches junto a sus puertos troncales y de acceso (numeral 3.2). Ademas, tambien es un signo de que se asignaron exitosamente las direcciones IP de cada dispositivo segun la tabla de direccionamiento. 

Verifique  que el  protocolo  STP  esté  configurado.  ¿Qué  comando  CISCO  debeutilizar?¿Cuál  Switch  fue asignado como puenteraíz?¿Por qué?
- Para verificar la informacion del protocolo STP utilizamos el comando "show spanning-tree" en el switch 1. Con la informacion dada a partir de ejecutar el comando, podemos saber que el switch 1 fue asignado como puente raiz ya que hay un mensaje explicito que lo afirma (Imagen 10). Esto debido al analisis de 2 items o caracteristicas, las cuales son la prioridad y MAC address buscando el valor mas bajo.

![Image10](https://github.com/mnuP/WikiLab2/blob/main/showSTP.png)
> Imagen 10 - Comando show spanning-tree SW1.

Verifique que sea posible hacer Telnet desde un PCa los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar?Capture la verificación realizada.
- Para acceder a telnet se usara el comando "telnet _ip address_" de esta forma podremos acceder y configurar un router o switch remotamente (Imagen 11).

![Image11](https://github.com/mnuP/WikiLab2/blob/main/telnetR1.png)
> Imagen 11 - Telnet desde PC1 hacia R1.

Finalmente, se utilizo la herramienta de simulacion (Imagen 12) para analizar y ver de una manera mas detallada los protocolos al momento de generar trafico. En este caso centrandonos en los protocolos STP y ARP. 

![Image12](https://github.com/mnuP/WikiLab2/blob/main/trafico.png)
> Imagen 12 - Herramienta de simulacion.

El protocolo STP fue configurado para evitar los bucles en la red, este protocolo lo podemos ver activo al momento de ejecutar, por ejemplo, el comando ping desde alguno de los dispositivos asegudarando de esta forma un trafico ideal de la informacion y los datos. Por otro lado el protocolo ARP tambien lo logramos ver presente al momento de intentar mandar un mensaje, mas especificamente en este ejemplo el router realiza el protocolo ARP para solicitar la direccion fisica del dispositivo al cual le quiere enviar el mensaje. Esto se puede ver claramente en la Imagen 13 en donde se contruye y se envia una peticion por el puerto fa0/1 del R1.

![Image13](https://github.com/mnuP/WikiLab2/blob/main/contruccionARP.png)
> Imagen 13 - Modelo OSI.

***
## 5. Retos Presentados

Al momento de realizar el montaje y la configuracion de la red LAN no hubo mayor complicacion, ya que la metodologia se baso en seguir ordenadamente la serie de pasos brindados en las lecturas recomendadas. Sin embargo, las complicaciones empezaron al momento de realizar la verificacion general (numeral 3.4) por primera vez. Cuando se intento verificar la conectividad de los PCs, se tuvo exito al ejecutar el comando ping entre PCs de misma VLAN, sin embargo esto no resulto cuando se trataba de PCs de VLANs distintas o cuando se verificaba la conectividad con la puerta de enlace. 

Al enfrentarce a este reto, con acompañamiento del profesor encargado, se propuso realizar un proceso de "troubleshooting" verificando capa por capa la configuracion realizada, mas especificamente el grupo se centro en examinar las capas 2 y 3. Durante este proceso se reviso la configuracion de los distintos puertos de los switches, la configuracion de las VLANs y la asignacion de puertos a sus respectivas VLANs (capa 2) y ademas, chequear la configuracion de direcciones ip, mascaras de subred y puertas de enlace de cada uno de los nodos, switches y que el router cuente con cada una de las sub-interfaces requeridas. 

A partir de esta metodologia el grupo logro encontrar el error que impedia el buen funcionamiento de la red. El problema consistia en que se habia asignado incorrectamente el puerto troncal del router. En vez de que se indicara que el puerto fa0/1 era el puerto troncal que iba conectado con el switch 2, se configuro que este puerto fuese el fa0/2, siendo esto contrario a la topologia dada para la realizacion de la red y teniendo como resultado el problema mencionado. 

La solucion de este problema consistio en simplemente realizar una re-asignacion siguiendo exactamente la topologia brindada.

***
## 6. Conclusiones

***
## 7. Referencias

[1] J. M. Aranda, "Simulación red LAN", 2023, Práctica de Laboratorio No. 2 Configuración y simulación de Red LAN, Chia, Colombia.

[2] J. M. Aranda, "Lecture#3", Cisco Switch - Basic configuration. Slides, Chia, Colombia, Content Library.

[3] "Cisco Packet Tracer - Skills for All". skillsforall. https://skillsforall.com/learningcollections/cisco-packet-tracer (accedido el 3 de abril de 2023).
