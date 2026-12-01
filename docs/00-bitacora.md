# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Anade una entrada al final
de cada sesion y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias utiles; evita frases generales como "he trabajado en Proxmox".

## Sesion 01 - 13/10/26

- Objetivo: iniciar GitHub y la documentacion Markdown.
- Acciones realizadas: subida de la estructura de carpetas y archivos a GitHub.
- Decisiones y motivos: no llego a hacer falta a hacer ninguna decision o motivo, simplemente segui el enunciado.
- Pruebas y resultados: utilizando los comandos indicados en el ejercicio, se llego a subir toda la estructura de carpetas indicada.
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md).
- Incidencias y solucion o estado pendiente: PENDIENTE.
- Siguiente paso: realizar inventario del equipo donde ejecutaremos Proxmox.

## Sesion 02 - 15/10/26
- Objetivo: realizar inventario del equipo donde ejecutaremos Proxmox y documentarlo en los Markdown.
- Acciones realizadas: revision de inventariado de los componentes de un ordenador incial donde iba a ejecutarse Proxmox de manera nativa y del equipo donde esta albergada la VM de Proxmox 
- Decisiones y motivos: se decidio realizar el laboratiro de Proxmox en maquina virtual, debido a que el equipo inical no contaba con suficientes recursos para este trabajo 
- Pruebas y resultados: se utilizaron programas como CPU-Z y HWiNFO dentro de HirensBootCD para los requisitos del ordenador inicial; y para el ordenador donde ira la VM al contar con Linux, se utilizaron herramientas nativas y comandos de este mismo 
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md) y [Inventario Hardware](01-inventario-hardware.md).
- Incidencias y solucion o estado pendiente: no se encontro ninguna incidencia
- Siguiente paso: configurar red en VirtualBox para Laboratorio Proxmox.

## Sesion 03 - 20/10/26
- Objetivo: diseñar la red del Laboratorio Proxmox
- Acciones realizadas: Se realiza la documentacion de como sera la red de nuestro Proxmox y se realizo un pequeño diagrama junto para mejor entendimiento de como sera nuestra red.
- Decisiones y motivos: No fue necesario la realizacion de decisiones ni motivos.
- Pruebas y resultados: Se probo la creacion de diagramas desde el propio Markdown (mediante mermaid) y el resultado fue bastante satisfactorio.
- Documentos o evidencias: [Diagrama de red](02-diagrama-red.md).
- Incidencias y solucion o estado pendiente: no hubo ninguna incidencia.
- Siguiente paso: instalacion de Laboratorio Proxmox.

## Sesion 04 - 27/10/26
- Objetivo: instalacion de Laboratorio Proxmox
- Acciones realizadas: configuracion previa de la VM de Proxmox, instalacion de Proxmox, configuracion de las interfaces de red y comprobacion de acceso por web al Proxmox.
- Decisiones y motivos: No fue necesario la realizacion de decisiones ni motivos.
- Pruebas y resultados: Se probo que se pudiera acceder al Proxmox desde la web y el resultado fue exitoso.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md).
- Incidencias y solucion o estado pendiente: no hubo ninguna incidencia.
- Siguiente paso: mejoras y cambios de instalacion Laboratorio Proxmox 

## Sesion 04.1 - 10/11/26
- Objetivo: mejoras y cambios para instalacion Laboratorio Proxmox.
- Acciones realizadas: se realizaron mejoras y cambios en nuestra VM de Proxmox como: activar PAE/NX, KVM, cambiar interfaz sata a SCSI.
- Decisiones y motivos: Se realizo estos cambios para un mejor funcionamiento de nuestra VM.
- Pruebas y resultados: En ciertos aspectos, se nota una mejora bastante buena.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md#03-instalacion-proxmox) (se indica tanto la configuracion antigua como los cambios y mejoras).
- Incidencias y solucion o estado pendiente: no hubo ninguna incidencia.
- Siguiente paso: configuracion del nodo.

## Sesion 05 - 10/11/26
- Objetivo: configuracion del nodo.
- Acciones realizadas: Comprobacion y configuracion previa del nodo.
- Decisiones y motivos: El motivo de esto es tener un pequeño feedback para saber como luego configurar las maquinas virtuales del Proxmox.
- Pruebas y resultados: Por el momento no se ha probado nada.
- Documentos o evidencias: Se encuentra dentro del archivo [Instalacion de Proxmox](03-instalacion-proxmox.md#04-configuracion-base-del-nodo)
- Incidencias y solucion o estado pendiente: no hubo ninguna incidencia.
- Siguiente paso: mas configuraciones del nodo.

## Sesion 05.1 - 1/12/26
- Objetivo: continuacion configuracion del nodo.
- Acciones realizadas: Realizacion de nuevas configuraciones en el nodo.
- Decisiones y motivos: El motivo de esto a sido por añadido de configuraciones que mejoraran o daran mas margen de almacenamiento en nuestro Proxmox.
- Pruebas y resultados: Se probaron la creacion de usuario, de roles y asignacion de permisos con varios resultados segun los permisos asignados o quitados tenia.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md#04-configuracion-base-del-nodo).
- Incidencias y solucion o estado pendiente: No hubo ninguna incidencia.
- Siguiente paso: plantilla de Linux.

## Sesion 06 - 
- Objetivo: Plantilla de Linux
- Acciones realizadas: PENDIENTE
- Decisiones y motivos: PENDIENTE
- Pruebas y resultados: PENDIENTE
- Documentos o evidencias: [Plantilla de Linux](04-plantilla-linux.md).
- Incidencias y solucion o estado pendiente: PENDIENTE
- Siguiente paso: PENDIENTE

## Instrucciones bitacora
Anadir una entrada con esta estructura en cada sesion. El historial de
GitHub registra los commits; no hace falta incluir el hash del propio
commit dentro de su entrada de bitacora.

[Volver al indice](../README.md)
