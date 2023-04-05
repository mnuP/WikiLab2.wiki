# Laboratorio de Redes y Comunicación de Datos #2

***

## 1. Introducción

Para esta prueba de laboratorio, se le pidió al grupo realizar de forma exitosa la configuración y simulación de una red LAN implementando una topología dada, junto con su cableado estructurado. Para el desarrollo de este laboratorio, se utilizó un archivo de Cisco Packet Tracer de una actividad anteriormente realizada en el curso que contenía una sala de redes simulada con su cableado estructurado realizado. Para ello, el grupo identificó, junto con el documento prestado por el profesor, los pasos a seguir dentro de la sala de redes para completar satisfactoriamente la prueba de laboratorio.

***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez analizados los pendientes y estudiado los pasos a seguir, el grupo hizo uso de la herramienta Cisco Packet Tracer para visualizar la sala de redes, y poder trazar la ruta de trabajo dentro de Packer Tracer para realizar el laboratorio. La primera tarea consistió en identificar y organizar los dispositivos necesarios para el desarrollo del laboratorio. A los elementos de red utilizados se les darán dos grandes clasificaciones. Según la capa a la que pertenecen (hablaremos mayormente de capa 2 y 3) ó según si son dispositivos intermedios o terminales. Para los dispositivos terminales, usaremos seis PCs enumerados del 1 al 6 los cuales los la fuente o destino de los mensajes y datos. Por otro lado, para los dispositivos intermedios usaremos tres switches y un router, modelos Switch CISCO Serie 2960 y Router Cisco 2811 respectivamente, siendo estos los dispositivos que se encargaran de permitir la comunicación y el intercambio de información. En la Imagen 1 los dispositivos terminales (o hosts) se identifican con un circulo rojo, los intermedios con uno azul.

![Image1v](https://github.com/mnuP/WikiLab2/blob/main/DispositivosUT.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

Primeramente, se realizará un repaso de el cableado estructurado que ya se tenía preparado del laboratorio realizado anteriormente en el curso. Este cableado estructurado fue bastante sencillo de realizar, ya que inicialmente se hizo una conexión desde las PCs (Entrada FastEthernet) hasta cada montura de pared (Jack 3) y luego una conexión desde el “PunchDown 3” de la montura de pared hasta cualquiera de los PunchDown del Patch Panel B encontrado en el Rack 1, dentro del closet de cableado principal (ambas conexiones hechas con cable de cobre). Cabe resaltar que se buscó que las conexiones con los PunchDown del Patch Panel B siguieran una lógica o una secuencia para efectos de orden en el cableado, en este caso el numero de montura de pared "m" corresponde al numero de PunchDown "m" (numerado de derecha a izquierda empezando por 0 en el PatchPannel), en otras palabras, la montura numero 0 se conecta con el PunchDown numero 0 y así sucesivamente. Finalmente, se realizo la interconexión entre racks utilizando los Patch Pannels de interconexión 1, 2, 3 y 4 (Correspondientes con el numero de rack). Para realizar la interconexión se realizaron conexiones en grupos de 8 PunchDowns siguiendo la Tabla 1.

![Tabla 1 ](https://github.com/mnuP/WikiLab2/blob/main/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposición PunchDowns de PachPannels de Interconexión.


Finalmente, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado obteniendo la Imagen 1.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topología

Para la construcción de la topología en la sala de redes se siguió el diagrama brindado en la documentación del laboratorio [1], este paso es sumamente rápido y fácil ya que se contaba con la Sala de Redes previamente mencionada en el numeral 2.2 ya terminada, sin embargo debido a un error de escritura presentado en el diagrama se le tuvo que realizar una pequeña modificación cambiando los puertos de conexión. Mas específicamente el error consistía en que todos los puertos a excepción del puerto fa0/1 del router tenían un error en el numero, por lo tanto se reemplazo el numero erróneo "2" con el correcto "0" pasando de, por ejemplo, fa2/14 a fa0/14 (un puerto que si existe en el switch). 

***

## 3. Configuración y Verificación.

### 3.1 Configuración básica

La configuración básica de los dispositivos comienza por la asignación de Direcciones IP, Mascaras de subred y puertas de enlace a los distintos PCs siguiendo la tabla de direccionamiento red LAN[1]. Además, se realiza su debida verificación utilizando el comando "ipconfig /all" y comparando la asignación realizada con los valores dados en la tabla[1].

![Image2](https://github.com/mnuP/WikiLab2/blob/main/ipconfigp1.png)
> Imagen 3 - Verificación direccionamiento PC1.


Seguidamente se realizo el proceso de configuración básica de los Switches y Routers que consiste en básicamente asignar el nombre, las claves de la consola, vty y el modo privilegiado y el mensaje del día. En este caso, y en la configuración avanzada, siempre utilizando al terminar el comando "copy running-config startup-config" para guardar los cambios[2].

### 3.2 Configuración avanzada y creación de VLANs

Para la configuración avanzada se utilizaron la serie de pasos indicada en la lectura recomendada Swich Config[2]. Básicamente, consistió en la configuración de los puertos asignando modo de acceso o modo troncal a cada puerto (según la distribución indicada en la tabla de asignaciones de VLANs[1]) utilizando los comandos "switchport mode access", "switchport mode trunck". 

Seguidamente se realizo la creación de las diferentes VLANs y la asignación de sus respectivos nombres (VLAN 30: Tecnología, VLAN 15: Makteting, VLAN 10: Tesorería) utilizando el comando "name _nombre_". Finalmente, se realizo la asignación de puertos a cada una de las VLANs (nuevamente siguiendo la tabla de asignaciones), el proceso consiste en ingresar a la interface (puertos) utilizando el comando "interface range fa0/#-#" para luego asignar esa serie de puertos a la VLAN requerida utilizando el comando "switchport access VLAN #", este proceso se debe realizar con cada una de las VLANs. Cabe recalcar que para la asignación de los puertos a la VLAN de gestión (en este caso VLAN 99) se utiliza además del ya mencionado "swichtport mode trunk" el "switchport trunk native VLAN 99". Finalmente, se realiza la configuración de la interfaz de gestión asignándole a la VLAN 99 la dirección IP y mascara de subred indicada en la tabla de direccionamiento[1].

Para realizar la verificación de la configuración avanzada y la creación de las VLANs podemos utilizar diversos comandos. En este caso, para verificar la asignación de puertos y creación de VLANs utilizaremos "show vlan brief" (Imagen 4) y para la asignación de IP y mascara de subred utilizaremos "show running-config" (Imagen 5). Cabe recalcar que utilizando el comando "show running-config" también podemos verificar la asignación de puertos, sin embargo "show vlan brief" nos brinda un resumen mucho mas organizado[3]. 


![Image4](https://github.com/mnuP/WikiLab2/blob/main/show_vlan_brief.png)
> Imagen 4 - Verificación VLANs switch.

![Image5](https://github.com/mnuP/WikiLab2/blob/main/show_running_config.png)
> Imagen 5 - Verificación direccionamiento Switch.


Finalmente, la configuración realizada para el router. Para esta, también se hizo uso de los pasos dados en la lectura recomendada "Switch - Basic configuration" los cuales consisten en crear y configurar las subinterfaces para las diferentes VLANs que se han configurado previamente en los switches, para ello basta con acceder a la sub-interfaz utilizando el comando "interface fa0/0.#", ejecutar el comando "encapsulation dot1q #" (es importante recalcar que para la vlan de gestión "99" usaremos "native" al final del comando) y asignar la dirección IP y mascara de subred con el comando "ip address #.#.#.#  #.#.#.#" (en este caso esa será la puerta de enlace para los dispositivos de cada VLAN). 

Para este paso también podemos hacer una verificación para validar y corroborar que los datos fueron asignados correctamente. Para esto, vasta con utilizar el comando "show runnin-config" obteniendo la Imagen 6, en la cual se puede observar que todo fue asignado correctamente.


![Image6](https://github.com/mnuP/WikiLab2/blob/main/show_runnning_router.png)
> Imagen 6 - Verificación Sub-Interfaces Router.


### 3.4 Verificación General 

Para realizar la verificación final del funcionamiento general de la red LAN se realizaron pruebas de conectividad entre PCs de la misma VLAN (Imagen 7), PCs de distintas VLAN (Imagen 8) y de PCs con su puerta de enlace (Imagen 9). Para esto se utilizo el comando "ping", a continuación se muestran algunas de las pruebas exitosas al usar este comando.

![Image7](https://github.com/mnuP/WikiLab2/blob/main/PingMVLAN.png)
> Imagen 7 - Ping PC1 a PC4 (Misma VLAN).

![Image8](https://github.com/mnuP/WikiLab2/blob/main/PingDVLAN.png)
> Imagen 8 - Ping PC1 a PC5 (Distinta VLAN).

![Image9](https://github.com/mnuP/WikiLab2/blob/main/PingDG.png)
> Imagen 9 - Ping PC1 a Puerta de Enlace.

***
## 4. Respuesta a las preguntas y Protocolos Identificados

Las respuestas a la preguntas que aparecen en el documento guía han sido respondidas y documentadas a lo largo de esta WIKI. Sin embargo, esta sección busca sintetizar de forma organizada las respuestas a estas preguntas.

¿Qué comando TCP/IP debe utilizar (Para verificar la asignación de direcciones IP en cada una de las interfaces NIC de los PCs)? 
- Para ello se utilizo el comando "ipconfig /all" (Imagen 3).

¿Qué  comando  CISCO  debe utilizar (Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs)? 
- Se utilizo el comando "show vlan brief" (Imagen 4).

Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? 
- Se utilizo el comando "Ping" (Imagen 7).

¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 
- Si tienen conectividad (Imagen 9). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2).

¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?
- Si tienen conectividad (Imagen 8). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2). Además, también es un signo de que se asignaron exitosamente las direcciones IP de cada dispositivo según la tabla de direccionamiento. 

Verifique  que el  protocolo  STP  esté  configurado.  ¿Qué  comando  CISCO  debe utilizar?¿Cuál  Switch  fue asignado como puenteraíz?¿Por qué?
- Para verificar la información del protocolo STP utilizamos el comando "show spanning-tree" en el switch 1. Con la información dada a partir de ejecutar el comando, podemos saber que el switch 1 fue asignado como puente raíz ya que hay un mensaje explicito que lo afirma (Imagen 10). Esto debido al análisis de 2 ítems o características, las cuales son la prioridad y MAC address buscando el valor mas bajo.

![Image10](https://github.com/mnuP/WikiLab2/blob/main/showSTP.png)
> Imagen 10 - Comando show spanning-tree SW1.

Verifique que sea posible hacer Telnet desde un PCa los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar?Capture la verificación realizada.
- Para acceder a telnet se usara el comando "telnet _ip address_" de esta forma podremos acceder y configurar un router o switch remotamente (Imagen 11).

![Image11](https://github.com/mnuP/WikiLab2/blob/main/telnetR1.png)
> Imagen 11 - Telnet desde PC1 hacia R1.

Finalmente, se utilizo la herramienta de simulación (Imagen 12) para analizar y ver de una manera mas detallada los protocolos al momento de generar trafico. En este caso centrándonos en los protocolos STP y ARP. 

![Image12](https://github.com/mnuP/WikiLab2/blob/main/trafico.png)
> Imagen 12 - Herramienta de simulación.

El protocolo STP fue configurado para evitar los bucles en la red, este protocolo lo podemos ver activo al momento de ejecutar, por ejemplo, el comando ping desde alguno de los dispositivos asegurando de esta forma un trafico ideal de la información y los datos. Por otro lado el protocolo ARP también lo logramos ver presente al momento de intentar mandar un mensaje, mas específicamente en este ejemplo el router realiza el protocolo ARP para solicitar la dirección física del dispositivo al cual le quiere enviar el mensaje. Esto se puede ver claramente en la Imagen 13 en donde se construye y se envía una petición por el puerto fa0/1 del R1.

![Image13](https://github.com/mnuP/WikiLab2/blob/main/contruccionARP.png)
> Imagen 13 - Modelo OSI.

***
## 5. Retos Presentados

Al momento de realizar el montaje y la configuración de la red LAN no hubo mayor complicación, ya que la metodología se baso en seguir ordenadamente la serie de pasos brindados en las lecturas recomendadas. Sin embargo, las complicaciones empezaron al momento de realizar la verificación general (numeral 3.4) por primera vez. Cuando se intento verificar la conectividad de los PCs, se tuvo éxito al ejecutar el comando ping entre PCs de misma VLAN, sin embargo esto no resulto cuando se trataba de PCs de VLANs distintas o cuando se verificaba la conectividad con la puerta de enlace. 

Al enfrentarse a este reto, con acompañamiento del profesor encargado, se propuso realizar un proceso de "troubleshooting" verificando capa por capa la configuración realizada, mas específicamente el grupo se centro en examinar las capas 2 y 3. Durante este proceso se reviso la configuración de los distintos puertos de los switches, la configuración de las VLANs y la asignación de puertos a sus respectivas VLANs (capa 2) y además, chequear la configuración de direcciones ip, mascaras de subred y puertas de enlace de cada uno de los nodos, switches y que el router cuente con cada una de las sub-interfaces requeridas. 

A partir de esta metodología el grupo logro encontrar el error que impedía el buen funcionamiento de la red. El problema consistía en que se había asignado incorrectamente el puerto troncal del router. En vez de que se indicara que el puerto fa0/1 era el puerto troncal que iba conectado con el switch 2, se configuro que este puerto fuese el fa0/2, siendo esto contrario a la topología dada para la realización de la red y teniendo como resultado el problema mencionado. 

La solución de este problema consistió en simplemente realizar una re-asignación siguiendo exactamente la topología brindada.

***
## 6. Conclusiones

A partir de realizar, a pesar de los problemas, exitosamente el montaje de la red LAN se pudieron cumplir los objetivos propuestos para el laboratorio. Primero, se logro una comprensión a fondo de la configuración básica de los Switches y Routers, además del procedimiento para la creación de VLANs y los requerimientos para su funcionamiento dentro de la red (asignación de puertos, direccionamiento, etc). Además, se logro hacer un proceso de verificación para validar la correcta ejecución de la serie de pasos seguida para realizar el laboratorio, por ejemplo el uso de los comandos "show running-config" o "ping" para verificar la conectividad y de la herramienta de simulación para identificar los protocolos Spanning Tree (STP) y ARP. Finalmente, uno de los aprendizajes mas importantes fue el proceso de troubleshooting. Esto, debido a que gracias a realizar un proceso estructurado de resolución de problemas siguiendo una serie de pasos logramos formular una solución para las dificultades encontradas, además de construir una "guía" para resolver problemas  surgidos en el proceso de crear una red, siendo esto un aprendizaje sumamente valioso no solo para este sino para cualquier laboratorio futuro.

***
## 7. Referencias

[1] J. M. Aranda, "Simulación red LAN", 2023, Práctica de Laboratorio No. 2 Configuración y simulación de Red LAN, Chía, Colombia.

[2] J. M. Aranda, "Lecture#3", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[3] "Cisco Packet Tracer - Skills for All". skillsforall. https://skillsforall.com/learningcollections/cisco-packet-tracer (accedido el 3 de abril de 2023).
