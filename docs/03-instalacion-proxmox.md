# 03-instalacion-proxmox

## Objetivo
Configurar la maquina virtual de Proxmox e instalar Proxmox en ella

## Procedimiento y Evidencias
### Comprobar anfitrion
El proceso de investigacion de la maquina anfitrion ya lo realice en el ejercicio anterior de manera bastante detallada. Para acceder a el puede usar este enlace: [Inventario](01-inventario-hardware.md)

### Crear VM exterior
Primero crearemos la maquina virtual de Proxmox, insertando los parametros en la maquina que ya indicamos en la practica anterior de [inventariado](01-inventario-hardware.md).

- Nombre maquina virtual, Info del S.O y ISO utilizada
![ajustes-vm-1](../evidencias/capturas-o-salidas/03-instalacion-proxmox/01-Ajustes-maquina.png)

- Asignacion de RAM y vCPU

![ajustes-vm-2](../evidencias/capturas-o-salidas/03-instalacion-proxmox/02-Ajustes-maquina.png)

Justificacion mayor tamaño vCPU: en mi caso asigno mas de dos vCPU ya que, el equipo que voy a utilizar (indicado en la practica anterior de [inventariado](01-inventario-hardware.md)); cuenta con suficientes recursos como para ampliar un poco mas la cantidad de vCPU

- Creacion de disco virtual

![ajustes-vm-3](../evidencias/capturas-o-salidas/03-instalacion-proxmox/03-Ajustes-maquina.png)

### Configuracion de interfaces de red
Tendiendo la maquina creada, configuraremos las interfaces de red de nuestra maquina Proxmox, siguiendo el esquema de red que hicimos en la anterior practica [Diagrama de red](02-diagrama-red.md). Dejaremos una interfaz en NAT y la otra la configuraremos como una interfaz Host-Only

**NAT**

![NAT-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/04-Asignacion-NAT-maquina.png)

**Host-Only**

![Host-Only-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/05-Configuracion-Hostonly-maquina.png)

(Aunque el adaptador tenga DHCP habilitado, en nuestra maquina le asignaremos un IP fija; que eso se realizara mas adelante)

![Host-Only-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/06-Asignacion-Hostonly-maquina.png)

### Comprobar virtualizacion anidada
Ahora comprobaremos que podemos activar la virtualizacion anidada en nuestra maquina virtual. Esto esta indicado como Nested-VTx/AMD-V; que en mi caso si lo he podido activar
![virtanidada-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/07-Virtualizacion-anidada-maquina.png)

Tambien deberemos tener activada otra opcion llamada "Hardware Virtualization" para poder tener un mejor rendimento de virtualizacion en nuestra maquina virtual. En mi caso, puede activar esta opcion sin problema
![virthardware-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/08-Virtualizacion-hardware-maquina.png)]

### Otras configuraciones y mejoras para la VM
Ahora nos fijaremos en otras mejoras que podemos aplicar a nuestra maquina de Proxmox.
Primero activaremos la opcion PAE/NX
![mejoras-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/07-Virtualizacion-anidada-maquina.png)

Luego cambiaremos la paravirtualizacion de la predeterminada a KVM para mejor funcionamiento de la virtualizacion que albergara nuestra maquina de Proxmox

![mejoras-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/14-Mejora-virtualizacion-PAENX.png)

Despues, cambiaremos la interfaz de discos de SATA a virtioscsi y le indicaremos a esa misma interfaz que utilice la cache del I/O anfitrion

![mejoras-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/15-Mejora-discos-virtioscsi.png)

Y por ultimo, cambiaremos la configuracion anterior de disco de 120GBs dinamico; por uno de 80GBs fijo
![mejoras-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/16-Cambio-disco-Proxmox.png)
![mejoras-vm](../evidencias/capturas-o-salidas/03-instalacion-proxmox/17-Asignacion-nuevo-disco-Proxmox.png)

(Yo indique que fuera Unidad de estado solido para mayor velocidad del disco)

### Instalacion Proxmox
Al tener ya todo configurado perfectamente, inciaremos la instalacion de proxmox. Primero indicaremos el disco donde instalaremos Proxmox (en nuestro caso, el VDI que creamos antes)
![disco-instalacion](../evidencias/capturas-o-salidas/03-instalacion-proxmox/09-Disco-instalacion-Proxmox.png)

(Entre la configuracion del disco y la red, se configuran otros parametros como la region y la contraseña que usaremos; pero no lo vi interesante como para añadir capturas. Ademas en el resumen final vemos un poco esta configuracion)

Luego configuraremos la interfaz de red tal y como indicamos en nuestro [diagrama de red](02-diagrama-red.md) del ejercicio anterior(cuando este instalado, tendremos que configurar la de host-only)
![red-instalacion](../evidencias/capturas-o-salidas/03-instalacion-proxmox/10-Red-instalacion-Proxmox.png)

Y aqui un resumen de la configuracion que se ha puesto en Proxmox:
![resumen-instalacion](../evidencias/capturas-o-salidas/03-instalacion-proxmox/11-Resumen-instalacion-Proxmox.png)

### Configuraciones posteriores y comprobacion de que funciona
Al terminal la instalacion de Proxmox, tendremos que configurar la interfaz Host-Only desde su archivo de configuracion, tal como indicamos en nuestro [diagrama de red](02-diagrama-red.md); para poder acceder a Proxmox desde la web (que en mi caso, la interfaz Host-Only es la nic1)
![configuracion-red](../evidencias/capturas-o-salidas/03-instalacion-proxmox/12-Configuracion-interfaz-HostOnly.png)

### Comprobacion de acceso a red
Por ultimo, comprobaremos que mediante la IP que acabamos de configurar podemos acceder a nuestro Proxmox desde la web
![acceso-web-proxmox](../evidencias/capturas-o-salidas/03-instalacion-proxmox/13-Acceso-Proxmox-Web.png)

# 04-Configuracion base del nodo

## Objetivo
Realizar configuraciones base para nuestro nodo Proxomox

### Revisar donde se guardaran las cosas
Mediante los comandos mostrados en la captura, veremos como esta repartido el disco y donde se almacenaran las cosas
![reparto-disco-proxmox](../evidencias/capturas-o-salidas/04-configuracion-nodo/01-Comprobacion-reparto-disco.png)

- En la particion local se almacenaran las ISOs, plantillas y copias de seguridad
- En la particion local-lvm se almacenan los VDI de las maquinas
- En la particion pve-root contiene el sistema operativo Proxmox

| Almacenamiento | Capacidad | Utilizado | Disponible |
|---|---|---|---|
| local | 29,37GiB | 4,13GiB | 23,64GiB |
| local-lvm | 29,91GiB | 0GiB | 29,91GiB |
| pve-root | 30GiB | 4,2GiB | 24GiB |

### Ampliación: añade un segundo disco virtual y preparalo como destino de las copias
Antes de crear y añadir un nuevo disco a nuestra nueva maquina, comprobaremos la configuracion de discos que tenemos en nuestro mediante lsblk (esto lo haremos para luego comparar cuando el disco este añadido)
![comprobacion-discos-anterior](../evidencias/capturas-o-salidas/04-configuracion-nodo/07-Comprobacion-configuracion-discos-antes.png)

Ahora crearemos un nuevo VDI para nuestra maquina virtual de unos 20GB, este lo destinaremos para hacer el destino de copias de nuestra maquina Proxmox (explicado mas adelante)

![creacion-nuevo-disco](../evidencias/capturas-o-salidas/04-configuracion-nodo/08-Creacion-segundo-VDI.png)


Y lo asignaremos a nuestra maquina virtual de Proxmox
![asignacion-nuevo-disco](../evidencias/capturas-o-salidas/04-configuracion-nodo/09-Asignacion-segundo-VDI.png)

Al tener todo esto hecho, enchufaremos nuestro Proxmox de nuevo y mediante el comando mostrado en la captura; mostraremos que se añadio correctamente

![comprobacion-discos-posterior](../evidencias/capturas-o-salidas/04-configuracion-nodo/10-Comprobacion-configuracion-discos-despues.png)

Ahora empezaremos a preparar el destino para albergar copias, para ello; primero deberemos ir al panel web del Proxmox y iremos a Discos → Directorio → Crear: Directorio, desde ahi asignaremos un sistema de archivos a nuestro nuevo disco (en nuestro caso ext4) y le asignaremos un nombre libre (en este caso copias-disco); tambien dejaremos habilitada agregar almacenamiento
![creacion-sistema-ficheros-nuevo-disco](../evidencias/capturas-o-salidas/04-configuracion-nodo/11-Creacion-sistema-ficheros-nuevo-disco.png)

Al terminar el proceso de creacion del sistema de ficheros en nuestro nuevo disco, iremos a Datacenter → Storage y comprobaremos que se ha creado nuestro disco
![comprobacion-creacion-sistema-ficheros-nuevo-disco](../evidencias/capturas-o-salidas/04-configuracion-nodo/12-Comprobacion-creacion-sistema-ficheros.png)

Por ultimo, editaremos su contenido para que admita "Respaldo" (basicamente, permitir copias) limitandolo solo a nuestro nodo y no compartido.

![permitir-copias-seguridad-nuevo-disco](../evidencias/capturas-o-salidas/04-configuracion-nodo/13-Configuracion-disco-copias.png)

Tambien quitaremos de la particion "local" la opcion de permitir Respaldo; para que se limite a hacer copias solo en nuestro nuevo disco y dejar ese disco con mas margen para plantillas y demas
![reconfiguracion-particion-local](../evidencias/capturas-o-salidas/04-configuracion-nodo/14-Reconfiguracion-particion-local.png)

Asi es como quedaria en el panel Proxmox
![vista-configuracion-web-Proxmox](../evidencias/capturas-o-salidas/04-configuracion-nodo/15-Revision-configuracion-discos-web.png)

Despues de todo esto, comprobaremos como a quedado la configuracion de discos de nuestro nodo mediante los siguientes comandos
![comprobacion-configuracion-discos](../evidencias/capturas-o-salidas/04-configuracion-nodo/16-Revision-configuracion-discos-final.png)

### Relaciona cada almacenamiento con su contenido
| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| `local` | Directory | `/var/lib/vz` | `/dev/sda3` → `pve-root` | Importar, Imagen ISO, Plantillas de contenedor | 23,53 GiB |
| `local-lvm` | LVM-thin | VG `pve`, thin pool `data` | `/dev/sda3` → `pve-data` | Imagen del disco, Contenedor | 29,91GB |
| `copia-disco` | Directory | `/mnt/pve/copia-disco` | `/dev/sdb1` | Respaldo (copias de seguridad) | 18,54 GiB |

### Relacionar las interfaces con el diagrama de red y pruebas de red
Primero comprobaremos con ip route la configuracion de las interfaces esta realizada tal y como pide la practica (y configuramos en [Diagrama de red](02-diagrama-red.md))

![comprobacion-red](../evidencias/capturas-o-salidas/04-configuracion-nodo/04-Comprobacion-interfaces-red.png)

Luego comprobaremos que podemos hacer una peticion DNS

![comprobacion-DNS](../evidencias/capturas-o-salidas/04-configuracion-nodo/05-Comprobacion-DNS.png)

Y por ultimo, comprobaremos que podemos actualizar nuestra maquina Proxmox
![comprobacion-actualizacion](../evidencias/capturas-o-salidas/04-configuracion-nodo/06-Comprobacion-actualizacion-Proxmox1.png)

![comprobacion-actualizacion](../evidencias/capturas-o-salidas/04-configuracion-nodo/06-Comprobacion-actualizacion-Proxmox2.png)

### Revisar quien puede administrar nodo
Mediante el comando mostrado en la captura de pantalla, se muestran los usuarios que tenemos en nuestro Proxmox; por el momento solo contamos con el usuario creado durante la instalacion
![usuarios-proxmox](../evidencias/capturas-o-salidas/04-configuracion-nodo/02-Comprobacion-usuarios.png)

En cuanto el firewall, de momento tampoco se ha aplicado ninguna configuracion, a si que; en esta captura muestro su estado actual
![estado-firewall-proxmox](../evidencias/capturas-o-salidas/04-configuracion-nodo/03-Comprobacion-firewall.png)

#### Ejercicio guiado: crear y probar un acceso limitado
**1. Crea la cuenta de prueba. Desde la sesión administrativa, abre Datacenter → Permisos → Usuarios → Añadir. Escribe alumno-lectura, elige el dominio Proxmox VE authentication server (pve), establece una contraseña de laboratorio y deja la cuenta habilitada, sin grupos. Su identificador será alumno-lectura@pve**
![creacion-ususario](../evidencias/capturas-o-salidas/04-configuracion-nodo/17-Creacion-usuario.png)

**2. Entra sin asignarle un rol. Abre el panel en la ventana privada e inicia sesión con alumno-lectura, su contraseña y el dominio pve. Comprueba el usuario que aparece en la esquina del panel. La cuenta puede identificarse, pero aún no debe poder consultar el estado del nodo. Según la versión, el nodo puede estar oculto o su información no estar disponible.**
![ususario-sin-rol](../evidencias/capturas-o-salidas/04-configuracion-nodo/18-Acceso-ususario-sin-rol.png)

**3. Crea el rol. Vuelve a la sesión administrativa y abre Datacenter → Permisos → Roles → Crear. Llámalo AulaLectura y selecciona solo Sys.Audit. No añadas privilegios de modificación, consola o apagado. Si el rol ya existe, comprueba su lista de privilegios.**
![creacion-rol-ususario](../evidencias/capturas-o-salidas/04-configuracion-nodo/19-Creacion-rol-Proxmox.png)

**4. Asígnalo al nodo. En Datacenter → Permisos → Añadir → Permiso de usuario, completa:**
| Campo | Valor del ejemplo |
|---|---|
| Ruta | /nodes/pve-apellido |
| Usuario | alumno-lectura@pve |
| Rol | AulaLectura |
| Propagar | Desmarcado |

**No uses / como ruta para este ensayo. En la ventana privada, cierra la sesión de prueba y vuelve a entrar para actualizar la interfaz.** 
![asignacion-ususario-rol](../evidencias/capturas-o-salidas/04-configuracion-nodo/20-Asignacion-rol-ususario.png)

**Selecciona el nodo y abre Resumen: ahora debes poder consultar su estado.**
![ususario-con-rol](../evidencias/capturas-o-salidas/04-configuracion-nodo/21-Acceso-usuario-con-rol.png)

**5. Comprueba una operación permitida y otra denegada. En dos pestañas nuevas de esa misma ventana privada, abre estas direcciones adaptadas a tu nodo:**
```text
https://192.168.56.10:8006/api2/json/nodes/pve-apellido/status
https://192.168.56.10:8006/api2/json/nodes/pve-apellido/syslog?limit=1
```
**La primera debe devolver datos del estado del nodo en formato JSON: busca uptime, cpu o memory. La segunda debe rechazarse por falta de Sys.Syslog, con código HTTP 403. Son dos consultas de lectura; no modifican el sistema ni requieren crear un token.**

**Si necesitas ver el código HTTP, abre las herramientas del navegador con F12, selecciona Red y recarga la dirección. Un 401 indica que debes revisar la sesión; un 404 requiere comprobar la ruta y el nombre del nodo. Esos errores no demuestran la restricción que buscamos. Si puedes leer el registro, revisa qué cuenta estás usando y si tiene otros roles o grupos.**

Lo que sale al entrar en status

![ver-status-ususario-con-rol](../evidencias/capturas-o-salidas/04-configuracion-nodo/22-Acceso-usuario-con-rol-a-status.png)

Lo que sale al entrar en syslog

![ver-syslog-ususario](../evidencias/capturas-o-salidas/04-configuracion-nodo/23-Acceso-usuario-a-syslog.png)

**6. Retira el permiso y repite la consulta. Como administrador, elimina solo la asignación de AulaLectura a alumno-lectura@pve en la ruta del nodo. Mantén la cuenta y recarga status en la ventana privada. Ahora debe rechazarse por permisos. La cuenta sigue existiendo y puede iniciar sesión: lo que has retirado es su autorización para consultar el nodo.**

Quitando el permiso a `alumno-lectura`

![quitar-rol-ususario](../evidencias/capturas-o-salidas/04-configuracion-nodo/24-Quitar-rol-a-usuario.png)

Lo que sale en status

![ver-status-ususario-sin-rol](../evidencias/capturas-o-salidas/04-configuracion-nodo/25-Acceso-usuario-sin-rol-a-status.png)

**7. Guarda lo que has comprobado. Completa una tabla con el resultado real, junto con capturas de la asignación y de las consultas:**
| Cuenta y situacion | Prueba | Resultado previsto | Resultado obtenido y explicacion |
|---|---|---|---|
| alumno-lectura@pve, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Permitido, sin acceso al estado del nodo. Esto debido a que nuestro usuario no tiene el permiso de Sys.Audit |
| Con AulaLectura en el nodo | Consultar status | Permitido | Permitido. Ahora si puede ver el estado del servidor (tanto aqui como en la pagina web) debido a que ya tiene el permiso Sys.Audit |
| Con AulaLectura en el nodo | Consultar syslog | Denegado, HTTP 403 | Denegado, HTTPS. Esto debido a que como indica la propia pagina, no tenemos permiso de Sys.Log (no podemos leer logs del sistema) |
| Tras retirar la asignación | Consultar status | Denegado, HTTP 403 | Denegado, HTTPS. Ahora ya no podemos ver el estado del servidor (tanto aqui como en la pagina web) debido a que ya no tiene el permiso Sys.Audit |

### Ajustar el reparto de recursos
Aqui plasmaremos los cambios finales que tenemos, donde por ejemplo; el disco a sido reducido de tamaño, porque crear un disco fijo de 120GBs era demasiado pesado
| Recurso | CPU/vCPU | Ram | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Proxmox | 4 vCPU | 8 GiB totales | VDI principal de 80 GiB + VDI de copias de 20 GiB | Recursos totales asignados a Proxmox, incluyendo sus maquinas virtuales |
| srv-aso | 2 vCPU | 3 GiB | 18 GiB en `local-lvm` | Servidor Linux con servicios de red y administración |
| cli-linux | 2 vCPU | 2 GiB | 10 GiB en `local-lvm` | Cliente Linux para realizar las pruebas |
| Plantilla e ISOs | No aplica | No aplica | Reserva lógica de 10 GiB en `local` | Almacenar imágenes, plantillas y archivos auxiliares |
| Copias de seguridad | No aplica | No aplica | VDI secundario de 20 GiB (`copia-disco`) | Almacenar copias de seguridad de las VM y contenedores LXC |
| Margen de operacion | CPU compartida | 3 GiB dentro de Proxmox; aproximadamente 8 GB fuera para Fedora | |  1,91 GiB sin asignar a discos de VM en `local-lvm` y aproximadamente 13,5 GiB en `local`, suponiendo una reserva de 10 GiB | Mantener espacio para el funcionamiento del sistema y los archivos auxiliares |

(Si quiere ver la anterior reparticion de recursos, esta disponible en [Inventario Hardware](01-inventario-hardware.md)

## Comandos usados en 03 y 04
```bash
nano /etc/network/interfaces/
systemctl restart networking
pvesm status
df -h
lsblk
pvesm status
pvs
pveum user list
pve-firewall status
ip route 
ip -br addr 
```

## Incidencias totales
No llego a ocurrir ninguna incidencia durante la instalacion

## Conclusion total
Se tuvo que cambiar el disco antiguo por uno nuevo, debido a que crear un disco de 120GBs fijos era demasiado excesivo

[Volver al indice](../README.md)
