### Niveles 

 

* Característica  

	* Historia de Usuario  

		* Tarea 

### Desarrollo 

* Disk Nodes 

	* Yo como usuario de TECMFS quiero poder almacenar los datos del cliente, sus bits de paridad, en los nodos disco.
		* Convertir los datos en archivos binarios.
		* Distribuir los binarios en el sistema de Raid 5.
		* Calcular el bit de paridad para el grupode archivos. 

	* Yo como usuario de TECMFS enviar al nodo disco la configuración del IP/Port y el Path mediante un XML. 
		* Configurar a los Disk Nodes con el cliente de TCP/IP 
		* Establecer la comunicacion mediante archivos XML
		* Establecer el Puerto y la IP de cada Disk Node

	* Yo como usuario de TECMFS quiero verificar el tamaño de los nodos disco y la cantidad de bytes que cada uno de estos puede manejar.
		* Establecer un tamanio para los disk nodes
		* Establecer la cantidad de bloques que tienen los Disk Nodes 

	* Yo como usuario de TECMFS quiero implementar 4 nodos disco del esquema RAID 5.
		* Crear un sistema de carpetas que simulen el sistema de Raid 5
		* Asignar a las carpetas los bloques que les corresponden asi como los respectivos path's 

* Controller Node 

	* Yo como usuario de TECMFS quiero poder almacenar videos en discos que forman parte del RAID para permitir la reproducción inmediata cuando son solicitados. 
		* Configurar al NodeController como el servidor TCP/IP
		* Solicitar mediante sockets la informacion requerida

	* Yo como usuario de TECMFS quiero poder obtener la información de los videos que tengo guardados para conocer la información relevante del video que se va a reproducir. 
		* Recuperar la informacion del sistema Raid 5 en forma de archivos binarios.
		* Almacenar momentaneamente la informacion para luego ser remitida al reproductor de video

	*Yo como usuario de TECMFS quiero poder identificar claramente dónde exactamente se guardan los videos para realizar búsquedas de los videos que se quieran reproducir. 
		* Programar un metodo de busqueda.
		* Buscar en la informacion del Raid 5 lo solicitado.
		* Devolver el Path de la ubicacion del Video.
	
	* Yo como usuario de TECMFS quiero que los videos tengan almacenados metadata con los que pueda realizar búsquedas y así poder encontrar el video que se solicita reproducir. 
		* Hacer un atributo, o atributos que permitan almacenar informacion relevante del video.
		* Usar un sistema para almacenar la metadata

	* Yo como usuario de TECMFS quiero obtener la información solicitada de los videos almacenados en el RAID 
		* Hacer solicitudes mediante sockets
		* Comunicarse con el Node Controlles

	* Yo como usuario de TECMFS quiero poder permitir la reproducción de los videos a manera de streaming para que los videos solicitados sean reproducidos en tiempo real. 
		* Enviar los videos en forma binaria. 
		* Utilizar las herramientas de streaming de Qt para facilitar la ejecucion

	* Yo como usuario de TECMFS quiero agregar un nuevo video o eliminar un video existente para administrar los videos disponibles a reproducir.
		* Administrar los videos del sistema de archivos
		* Comunicar las acciones tomadas mediante archivos JSON 

	* Yo como usuario de TECMFS quiero agregar nueva metadata o actualizarla, para los videos disponibles, para que asegurarme que la información disponible sea la adecuada. 
		* Actualizar la metadata de los videos almacenados en Raid 5
		* Recuperar informacion del sistema de Raid 5

 	* Yo como usuario de TECMFS quiero poder buscar algún video almacenado en el RAID por su metadata, para poder filtrar la búsqueda y sea más fácil encontrar el video que se solicita reproducir. 
		* Anteriormente se menciono la comunicacion por sockets, y la actualizacion de informacion.

	* Yo como usuario de TECMFS quiero poder interactuar con un interfaz sencilla para poder monitorear el estado actual de cada bloque de cada nodo del RAID y asegurarme de que todo esté funcionando en su completitud. 

* Aplicación de Prueba 

	* Yo como usuario de TECMFS quiero tener una aplicación llamada KDM VideoPlayer para comprobar la funcionalidad de TECMFS 

	* Yo como usuario de KDM VP quiero poder reproducir videos desde mi aplicación mediante streaming. 

	* Yo como usuario de KDM VP quiero poder almacenar videos en TECMFS-Disk  

	* Yo como usuario de KDM VP quiero poder modificar la metadata de algún video ya existente 

	* Yo como usuario de KDM VP quiero contar con los controles básicos de reproducción de video (Reproducir, pausar, adelantar, retrasar) 

	* Yo como usuario de KDM VP quiero contar con un motor de búsqueda que me permita seleccionar videos de acuerdo a su metadata. 