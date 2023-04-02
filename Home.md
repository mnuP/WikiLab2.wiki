# Laboratorio Redes y Comunicacion de Datos #2

***

## Introduccion

Para esta prueba de laboratorio, se le pidió al grupo realizar de forma exitosa la configuración y simulación de una red LAN implementando una topologia dada, junto con su cableado estructurado. Para el desarrollo de este laboratorio, se utilizo un archivo de Cisco Packet Tracer de una actividad anteriormente realizada en el curso, que contenía una sala de redes simulada con su cableado estructurado realizado. Para ello, el grupo identificó junto con el documento prestado por el profesor, los pasos a seguir dentro de la sala de redes para completar satisfactoriamente la prueba de laboratorio.

***
## Montaje

### Dispositivos Utilizados 

Una vez analizados los pendientes y estudiado los pasos a seguir, el grupo hizo uso de la herramienta Cisco Packet Tracer para visualizar la sala de redes, y poder trazar la ruta de trabajo dentro de Packer Tracer para realizar el laboratorio. La primera tarea consistio en identificar y organizar los dispositivos necesarios para el desarrollo del laboratorio. Los elementos de red utilizados se les daran dos grandes clasificasiones. Segun la capa a la que pertenecen (hablaremos mayormente de capa 2 y 3) ó segun si son dispositivos intermedios o terminales. Para los dispositivos terminales, usaremos seis PCs enumerados del 1 al 6 los cuales los la funte o destino de los mensajes y datos. Por otro lado, para los dispositivos intermedios usaremos tres switches y un router, modelos Switch CISCO Serie 2960 y Router Cisco 2811 respectivamente, siendo estos los dispositivos que se encargaran de permitir la comunicacion y el intercambio de informacion. En la Imagen 1 los dispositivos terminales (o hosts) se identifican con un circulo rojo, los intermedios con uno azul.

![Image1v](https://github.com/mnuP/WikiLab2/blob/main/DispositivosUT.png)

Imagen 1 - Elementos de Red.


### Sala de Redes

Primeramente, se realizara un repaso de el cableado estructurado que ya se tenía preparado del laboratorio realizado anteriormente en el curso. Este cableado estructurado fue bastante sencillo de realizar, ya que inicialmente se hizo una conexión desde las PCs (Entrada FastEthernet) hasta cada montura de pared (Jack 3) y luego una conexión desde el “PunchDown 3” de la montura de pared hasta cualquiera de los PunchDown del Patch Panel B encontrado en el Rack 1, dentro del closet de cableado principal (ambas conexiones hechas con cable de cobre). Cabe resaltar que se buscó que las conexiones con los PunchDown del Patch Panel B siguieran una lógica o una secuencia para efectos de orden en el cableado, en este caso el numero de montura de pared "m" corresponde al numero de PunchDown "m" (numerado de derecha a izquierda empezando por 0 en el PatchPannel), en otras palabras, la montura numero 0 se conecta con el PunchDown numero 0 y asi sucesivamente. Finalmente, se realizo la interconexion entre racks utilizando los Patch Pannels de interconexion 1, 2, 3 y 4 (Correspondientes con el numero de rack). Para realizar la interconexion se realizaron conexiones en grupos de 8 PunchDowns siguiendo la Tabla 1.

![Tabla 1 ](https://github.com/mnuP/WikiLab2/blob/main/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)

Tabla 1 - Disposicion PunchDowns de PachPannels de Interconexion.

Finalmente, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado obteniendo la Imagen 1.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)

Imagen 2 - Sala de Redes.

### Topologia

Para la construccion de la tolopogia en la sala de redes se siguio el diagrama brindado en la documentacion del laboratorio [1], este paso es sumamente rapido y facil ya que se contaba con la Sala de Redes previamente mencionada ya terminada, sin embargo debido a un error de escritura presentado en el diagrama se le tuvo que realizar una pequeña modificacion cambiando los puertos de conexion. Mas especificamente el error consistia en que todos los puertos a escepcion del puerto fa0/1 del router tenian un error en el numero, por lo tanto se reemplazo el numero erroneo "2" con el correcto "0" pasando de, por ejemplo, fa2/14 a fa0/14 (un puerto que si existe en el switch). 

***

## Configuracion y Verificacion.

### Configuracion basica

La configuracion basica de los dispostivos comienza por la asignacion de Direcciones IP, Mascaras de subred y puertas de enlace a los distintos PCs siguiendo la tabla de direccionamiento red LAN [1]. Ademas, se realiza su debida verificacion utilizando el comando "ipconfig /all" y comparando la asignacion realizada con los valores dados en la tabla [1].



***



