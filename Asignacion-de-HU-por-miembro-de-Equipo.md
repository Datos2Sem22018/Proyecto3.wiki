### Niveles 

 

* Característica  
	* Historia de Usuario  
		* Tarea 

### Desarrollo 

* Disk Nodes 

	* Yo como usuario de TECMFS quiero poder almacenar los datos del cliente, sus bits de paridad, en los nodos disco.
		* Convertir los datos en archivos binarios.(**Daniel**)
		* Distribuir los binarios en el sistema de Raid 5. (**Mariano**)
		* Calcular el bit de paridad para el grupo de archivos. (**Daniel**) 

	* Yo como usuario de TECMFS enviar al nodo disco la configuración del IP/Port y el Path mediante un XML. 
		* Configurar a los Disk Nodes con el cliente de TCP/IP (**Mariano**)
		* Establecer la comunicación mediante archivos XML (**Daniel**)
		* Establecer el Puerto y la IP de cada Disk Node (**Mariano**)

	* Yo como usuario de TECMFS quiero verificar el tamaño de los nodos disco y la cantidad de bytes que cada uno de estos puede manejar.
		* Establecer un tamaño para los disk nodes (**Mariano**)
		* Establecer la cantidad de bloques que tienen los Disk Nodes (**Daniel**)

	* Yo como usuario de TECMFS quiero implementar 4 nodos disco del esquema RAID 5.
		* Crear un sistema de carpetas que simulen el sistema de Raid 5 (**Mariano**)
		* Asignar a las carpetas los bloques que les corresponden, así como los respectivos path's (**Mariano**)

* Controller Node 

	* Yo como usuario de TECMFS quiero poder almacenar videos en discos que forman parte del RAID para permitir la reproducción inmediata cuando son solicitados. 
		* Configurar al NodeController como el servidor TCP/IP (**Mariano**)
		* Solicitar mediante sockets la información requerida (**Daniel**)

	* Yo como usuario de TECMFS quiero poder obtener la información de los videos que tengo guardados para conocer la información relevante del video que se va a reproducir. 
		* Recuperar la información del sistema Raid 5 en forma de archivos binarios. (**Daniel**)
		* Almacenar momentáneamente la información para luego ser remitida al reproductor de video (**Daniel**)

	*Yo como usuario de TECMFS quiero poder identificar claramente dónde exactamente se guardan los videos para realizar búsquedas de los videos que se quieran reproducir. 
		* Programar un método de búsqueda. (**Karla**)
		* Buscar en la información del Raid 5 lo solicitado.(**Karla**)
		* Devolver el Path de la ubicación del Video.(**Daniel**)
	
	* Yo como usuario de TECMFS quiero que los videos tengan almacenados metadata con los que pueda realizar búsquedas y así poder encontrar el video que se solicita reproducir. 
		* Hacer un atributo, o atributos que permitan almacenar información relevante del video.(**Mariano**)
		* Usar un sistema para almacenar la metadata (**Mariano**)

	* Yo como usuario de TECMFS quiero obtener la información solicitada de los videos almacenados en el RAID 
		* Hacer solicitudes mediante sockets (**Daniel**)
		* Comunicarse con el Node Controller (**Daniel**)

	* Yo como usuario de TECMFS quiero poder permitir la reproducción de los videos a manera de streaming para que los videos solicitados sean reproducidos en tiempo real. 
		* Enviar los videos en forma binaria. (**Daniel**)
		* Utilizar las herramientas de streaming de Qt para facilitar la ejecución (**Karla**)

	* Yo como usuario de TECMFS quiero agregar un nuevo video o eliminar un video existente para administrar los vídeos disponibles a reproducir.
		* Administrar los videos del sistema de archivos (**Mariano**)
		* Comunicar las acciones tomadas mediante archivos JSON (**Daniel**)

	* Yo como usuario de TECMFS quiero agregar nueva metadata o actualizarla, para los videos disponibles, para que asegurarme que la información disponible sea la adecuada. 
		* Actualizar la metadata de los videos almacenados en Raid 5 (**Karla**)
		* Recuperar información del sistema de Raid 5 (**Daniel**)

 	* Yo como usuario de TECMFS quiero poder buscar algún video almacenado en el RAID por su metadata, para poder filtrar la búsqueda y sea más fácil encontrar el video que se solicita reproducir. 
		* Anteriormente se mencionó la comunicación por sockets, y la actualización de información.

	* Yo como usuario de TECMFS quiero poder interactuar con un interfaz sencilla para poder monitorear el estado actual de cada bloque de cada nodo del RAID y asegurarme de que todo esté funcionando en su completitud.
		* Crear una interfaz sencilla en QT para manipular el Node Controller (**Mariano**)
		* Vincular la interfaz con la lógica de Node Controller (**Mariano**)
		* Mostrar la interfaz en pantalla (**Mariano**)

* Aplicación de Prueba KDM

	* Yo como usuario quiero tener una aplicación llamada KDM VideoPlayer para comprobar la funcionalidad de TECMFS
		* Implementar una aplicación llamada KDM (**Karla**)
		* Crear una interfaz en Qt para mostrar en pantalla (**Karla**)
		* Mostrar la interfaz en pantalla (**Karla**)

	* Yo como usuario de KDM VP quiero poder reproducir videos desde mi aplicación mediante streaming. 
		* Permitir que la aplicación haga Streaming de video (**Karla**)
		* Mostrar el video en pantalla (**Karla**)

	* Yo como usuario de KDM VP quiero poder almacenar videos en TECMFS-Disk
		* Almacenar el video en mediante la Aplicación NodevController (**Mariano**)
		* Enviar el Video en forma de archivos binarios a Node Controller para su posterior almacenamiento (**Daniel**) 

	* Yo como usuario de KDM VP quiero poder modificar la metadata de algún video ya existente 
		* Seleccionar vídeos para modificar la metadata (**Karla**)
		* Aplicar cambios a la metadata (**Mariano**)
		* Enviar los cambios mediante Sockets (**Daniel**)
	* Yo como usuario de KDM VP quiero contar con los controles básicos de reproducción de vídeo (Reproducir, pausar, adelantar, retrasar) 
		* Mostrar en la interfaz los botones solicitados (**Karla**)
		* Programar los botones solicitados (**Karla**)
		* Mostrar mediante un video que los controles funcionan (**Karla**)

	* Yo como usuario de KDM VP quiero contar con un motor de búsqueda que me permita seleccionar videos de acuerdo a su metadata. 
		* Solicitar búsquedas a Node Controller (**Daniel**)
		* Recibir archivos provenientes del Node Controller.(**Daniel**)