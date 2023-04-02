# Laboratorio Redes y Comunicacion de Datos #2

## Introduccion

Para esta prueba de laboratorio, se le pidió al grupo realizar de forma exitosa la configuración y simulación de una red LAN implementando una topologia dada, junto con su cableado estructurado. Para el desarrollo de este laboratorio, se utilizo un archivo de Cisco Packet Tracer de una actividad anteriormente realizada en el curso, que contenía una sala de redes simulada con su cableado estructurado realizado. Para ello, el grupo identificó junto con el documento prestado por el profesor, los pasos a seguir dentro de la sala de redes para completar satisfactoriamente la prueba de laboratorio.


## Dispositivos Usados (Cableado estructurado, creación de red LAN, VLAN y sus configuraciones)

### Sala de Redes

Una vez analizados los pendientes y estudiado los pasos a seguir, el grupo hizo uso de la herramienta Cisco Packet Tracer para visualizar la sala de redes, y poder trazar la ruta de trabajo e identificar los elementos y recursos existentes dentro de Packer Tracer necesarios para resolver los ítems pendientes dentro de la sala de redes. Primeramente, se realizara un repaso de el cableado estructurado que ya se tenía preparado del laboratorio realizado anteriormente en el curso. Este cableado estructurado fue bastante sencillo de realizar, ya que inicialmente se hizo una conexión desde las PCs (Entrada FastEthernet) hasta cada montura de pared (Jack 3) y luego una conexión desde el “PunchDown 3” de la montura de pared hasta cualquiera de los PunchDown del Patch Panel B encontrado en el Rack 1, dentro del closet de cableado principal (ambas conexiones hechas con cable de cobre). Cabe resaltar que se buscó que las conexiones con los PunchDown del Patch Panel B siguieran una lógica o una secuencia para efectos de orden en el cableado, en este caso el numero de montura de pared "m" corresponde al numero de PunchDown "m" (numerado de derecha a izquierda empezando por 0 en el PatchPannel), en otras palabras, la montura numero 0 se conecta con el PunchDown numero 0 y asi sucesivamente. Finalmente, se realizo la interconexion entre racks utilizando los Patch Pannels de interconexion 1, 2, 3 y 4 (Correspondientes con el numero de rack). Para realizar la interconexion se realizaron conexiones en grupos de 8 PunchDowns siguiendo la Tabla 1.

![Tabla 1 ](https://github.com/mnuP/WikiLab2/blob/main/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)

Tabla 1 - Disposicion PunchDowns de PachPannels de Interconexion

***



