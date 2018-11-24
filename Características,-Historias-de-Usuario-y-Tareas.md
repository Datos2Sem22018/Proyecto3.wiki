### Niveles 

 

* Característica  

* Historia de Usuario  

* Tarea 

### Desarrollo 

* Disk Nodes 

* Almacenar los datos del cliente, sus bits de paridad, en los nodos disco. 

*Enviar al nodo disco la configuración del IP/Port y el Path mediante un XML. 

*Verificar el tamaño de los nodos disco y la cantidad de bytes que cada uno de estos puede manejar. 

*Implementar 4 nodos disco del esquema RAID 5. 

* Controller Node 

* Yo como usuario de TECMFS quiero poder almacenar videos en discos que forman parte del RAID para permitir la reproducción inmediata cuando son solicitados. 

* Yo como usuario de TECMFS quiero poder obtener la información de los videos que tengo guardados para conocer la información relevante del video que se va a reproducir. 

*Yo como usuario de TECMFS quiero poder identificar claramente dónde exactamente se guardan los videos para realizar búsquedas de los videos que se quieran reproducir. 

* Yo como usuario de TECMFS quiero que los videos tengan almacenados metadata con los que pueda realizar búsquedas y así poder encontrar el video que se solicita reproducir. 

* Yo como usuario de TECMFS quiero obtener la información solicitada de los videos almacenados en el RAID 

* Yo como usuario de TECMFS quiero poder permitir la reproducción de los videos a manera de streaming para que los videos solicitados sean reproducidos en tiempo real. 

* Yo como usuario de TECMFS quiero agregar un nuevo video o eliminar un video existente para administrar los videos disponibles a reproducir. 

* Yo como usuario de TECMFS quiero agregar nueva metadata o actualizarla, para los videos disponibles, para que asegurarme que la información disponible sea la adecuada. 

* Yo como usuario de TECMFS quiero poder buscar algún video almacenado en el RAID por su metadata, para poder filtrar la búsqueda y sea más fácil encontrar el video que se solicita reproducir. 

* Yo como usuario de TECMFS quiero poder interactuar con un interfaz sencilla para poder monitorear el estado actual de cada bloque de cada nodo del RAID y asegurarme de que todo esté funcionando en su completitud. 

* Aplicación de Prueba 

* Yo como usuario de TECMFS quiero tener una aplicación llamada KDM VideoPlayer para comprobar la funcionalidad de TECMFS 

* Yo como usuario de KDM VP quiero poder reproducir videos desde mi aplicación mediante streaming. 

* Yo como usuario de KDM VP quiero poder almacenar videos en TECMFS-Disk  

* Yo como usuario de KDM VP quiero poder modificar la metadata de algún video ya existente 

* Yo como usuario de KDM VP quiero contar con los controles básicos de reproducción de video (Reproducir, pausar, adelantar, retrasar) 

* Yo como usuario de KDM VP quiero contar con un motor de búsqueda que me permita seleccionar videos de acuerdo a su metadata. 