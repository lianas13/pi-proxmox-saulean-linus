 
# Fase 3 — Instalación de Proxmox VE

## 1. Objetivo

Instalar y configurar Proxmox VE como plataforma de virtualización para el desarrollo del proyecto de infraestructura, utilizando VirtualBox como entorno de instalación.

## 2. Preparación de la máquina virtual

Se creó una máquina virtual en VirtualBox para instalar Proxmox VE.

La máquina virtual se configuró con los recursos necesarios para ejecutar el hipervisor y permitir posteriormente la creación y gestión de máquinas virtuales y contenedores.

Para la instalación se utilizó la imagen ISO de Proxmox VE, configurada como medio de arranque.

## 3. Instalación de Proxmox VE

Se inició la máquina virtual desde la imagen ISO de Proxmox VE y se seleccionó la opción de instalación gráfica.

Durante el proceso de instalación se realizaron los siguientes pasos:

1. Aceptación de las condiciones de licencia.
2. Selección del disco de instalación.
3. Configuración de la ubicación, zona horaria y distribución del teclado.
4. Establecimiento de la contraseña del usuario `root` y del correo electrónico.
5. Configuración de los parámetros de red y del nombre del servidor.
6. Confirmación de la configuración e instalación del sistema.

Al finalizar la instalación, se reinició la máquina virtual para iniciar Proxmox VE.

## 4. Acceso a la interfaz web de Proxmox

Una vez iniciado Proxmox VE, se accedió a su interfaz de administración mediante un navegador web.

La interfaz está disponible a través del puerto `8006`, utilizando HTTPS:

```text
https://IP_DEL_SERVIDOR:8006
```

Se inició sesión utilizando el usuario `root` y la contraseña configurada durante la instalación, seleccionando el método de autenticación **Linux PAM**.

## 5. Comprobación de la instalación

Tras completar la instalación y acceder a la interfaz web, se realizaron comprobaciones desde la terminal del servidor mediante los siguientes comandos:

```bash
hostnamectl
ip -br addr
pveversion
df -h
```

## 6. Conclusión

Se completó la instalación de Proxmox VE en el entorno virtualizado y se accedió a su interfaz de administración web.

También se realizaron las comprobaciones iniciales del sistema, dejando preparado el entorno para continuar con las siguientes fases del proyecto.



## Fase 4. Configuración base del nodo

En esta fase he comprobado el almacenamiento, la red, los usuarios y los recursos de Proxmox antes de crear las máquinas virtuales. El nodo se llama `pve` y tiene instalada la versión 9.2.2 de Proxmox VE.

### 1. Almacenamiento del nodo

#### 1.1. Identificación de discos

He entrado en Nodo > Disks y he identificado el disco virtual de instalación de Proxmox. Se trata de `/dev/sda`, de 80 GiB (85,90 GB en el panel), con tabla GPT. Este disco corresponde al VDI de instalación de la máquina de VirtualBox; no es el disco físico del anfitrión. El nombre exacto del archivo VDI no aparece en las evidencias.

Para comprobar las particiones, los puntos de montaje y el almacenamiento he ejecutado:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
df -h
pvs
vgs
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent
```

| Dispositivo o volumen | Tamaño | Uso | Disco de origen |
|---|---:|---|---|
| `/dev/sda` | 80 GiB | Disco virtual de instalación | VDI de Proxmox |
| `/dev/sda1` | 1007 KiB | Arranque BIOS | `/dev/sda` |
| `/dev/sda2` | 512 MiB | Partición EFI (vfat) | `/dev/sda` |
| `/dev/sda3` | 79,50 GiB | Volumen físico LVM del grupo `pve` | `/dev/sda` |
| `pve/root` | 30,87 GiB | Sistema raíz ext4, montado en `/` | `/dev/sda3` |
| `pve/swap` | 4 GiB | Swap | `/dev/sda3` |
| `pve/data` | 32,75 GiB aprox. | Thin pool para invitados | `/dev/sda3` |
| Espacio libre del grupo `pve` | 9,88 GiB aprox. | Sin asignar | `/dev/sda3` |

`findmnt /` confirma que el sistema raíz está en `/dev/mapper/pve-root`. El thin pool tiene un uso inicial de datos del 0 % y de metadatos del 1,58 %. No he modificado las particiones.

**Evidencias:** [1](evidencias/fase-4/1.webp) · [2](evidencias/fase-4/2.webp) · [3](evidencias/fase-4/3.webp).

#### 1.2. Tipos de almacenamiento y contenido

Desde Datacenter > Storage he revisado los almacenamientos `local` y `local-lvm`. También he consultado el archivo de configuración:

```bash
cat /etc/pve/storage.cfg
```

| Almacenamiento | Backend | Ruta o pool | Disco que lo sostiene | Contenido habilitado | Espacio disponible aproximado |
|---|---|---|---|---|---:|
| `local` | Directory | `/var/lib/vz` | `/dev/sda`, volumen `pve-root` | ISO, plantillas CT, backups e importación | 24,65 GiB |
| `local-lvm` | LVM-thin | `pve/data` | `/dev/sda`, partición LVM | Discos de VM y volúmenes CT | 32,75 GiB |
| `copias-pi` | Directory | `/var/lib/pi-backups` | `/dev/sda`, volumen `pve-root` | Backup | 24,65 GiB compartidos con `local` |

He abierto la ventana Upload de ISO Images en `local` para comprobar que admite imágenes ISO. No he subido una imagen nueva. `local-lvm` trabaja con volúmenes de bloques y no ofrece un directorio para almacenar archivos ISO.

**Evidencias:** [4](evidencias/fase-4/4.webp) · [5](evidencias/fase-4/5.webp) · [6](evidencias/fase-4/6.webp) · [7](evidencias/fase-4/7.webp).

#### 1.3. Destino de las copias de seguridad

He creado un directorio específico para las copias y he comprobado en qué sistema de archivos se encuentra:

```bash
mkdir -p /var/lib/pi-backups
findmnt -T /var/lib/pi-backups
df -h /var/lib/pi-backups
```

En Datacenter > Storage > Add > Directory he registrado el almacenamiento con estos parámetros:

| Parámetro | Valor |
|---|---|
| ID | `copias-pi` |
| Directory | `/var/lib/pi-backups` |
| Content | Backup |
| Nodes | `pve` |
| Enable | Sí |
| Shared | No |
| Retención | Conservar todas las copias (`keep-all=1`) |

Después he ejecutado `pvesm status` y `cat /etc/pve/storage.cfg` para verificar que aparece activo y admite únicamente backups. La carpeta está en el volumen raíz y comparte espacio con `local`. Si falla el disco que contiene el VDI, se pueden perder tanto las máquinas como las copias. No he añadido un segundo disco ni realizado todavía ninguna copia; las copias se harán en la fase 9.

El inventario inicial indicaba 368 GiB disponibles en el anfitrión, pero queda pendiente comprobar el espacio libre del equipo actual antes de hacer crecer el VDI o generar copias.

**Evidencias:** [8](evidencias/fase-4/8.webp) · [9](evidencias/fase-4/9.webp) · [10](evidencias/fase-4/10.webp).

### 2. Configuración de red

He revisado las interfaces en Nodo > System > Network y he separado la conexión de salida a Internet de la red de gestión.

| Interfaz o bridge | Adaptador asociado | Dirección | Gateway | Función |
|---|---|---|---|---|
| `nic0` | NAT de VirtualBox | Sin IP propia | — | Puerto de `vmbr0` |
| `nic1` | Solo anfitrión | Sin IP propia | — | Puerto de `vmbr1` |
| `vmbr0` | `nic0` | `10.0.2.15/24` | `10.0.2.2` | Salida a Internet |
| `vmbr1` | `nic1` | `192.168.56.102/24` | Sin gateway | Gestión e invitados |

DNS: `10.0.2.3`. Acceso al panel: `https://192.168.56.102:8006`.

Inicialmente el nodo no podía acceder a Internet porque la puerta de enlace de NAT estaba asignada al bridge de gestión. He separado los bridges y comprobado que la puerta de enlace que responde en mi instalación es `10.0.2.2`, en lugar de `10.0.2.1` del ejemplo del profesor. La configuración es compatible con NAT normal; el modo exacto del adaptador de VirtualBox no aparece en las capturas.

Configuración de las interfaces (bloques relevantes):

```text
iface nic0 inet manual
iface nic1 inet manual

auto vmbr0
iface vmbr0 inet static
    address 10.0.2.15/24
    gateway 10.0.2.2
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet static
    address 192.168.56.102/24
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0
```

He aplicado los cambios con `ifreload -a` y comprobado la configuración mediante:

```bash
ip -br addr
ip route
cat /etc/network/interfaces
cat /etc/resolv.conf
ping -c 4 10.0.2.2
getent hosts deb.debian.org
apt update
```

| Prueba | Resultado |
|---|---|
| Interfaces y bridges | Activos |
| Acceso al panel desde el anfitrión | Correcto |
| Ping al gateway | 4 respuestas, 0 % de pérdida |
| Resolución DNS | Correcta |
| Repositorios Debian | Accesibles |
| Repositorios Enterprise de Proxmox y Ceph | Error 401 Unauthorized: requieren suscripción |

El acceso a Internet y la resolución de nombres funcionan. `apt update` no termina completamente sin errores debido a los repositorios Enterprise, que he dejado sin modificar. El ping a `8.8.8.8` tampoco respondió durante la prueba, pero las descargas de Debian confirman la conectividad.

**Evidencias:** [11](evidencias/fase-4/11.webp) · [12.1](evidencias/fase-4/12.1.webp) · [12.2](evidencias/fase-4/12.2.webp) · [13](evidencias/fase-4/13.webp).

### 3. Usuarios y permisos

He revisado los usuarios, permisos y grupos desde Datacenter > Permissions. Al principio solo existía `root@pam`, habilitado y sin fecha de caducidad. No había grupos ni ACL personalizadas. Root tiene acceso administrativo completo por defecto, aunque no aparezca una ACL explícita.

```bash
pveum user list
pveum role list
pveum acl list
```

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Finalidad |
|---|---|---|---|---|
| `root@pam` | Panel de Proxmox | Administración completa | Todo el nodo e instalación | Configuración y recuperación |
| `alumno-lectura@pve` | Panel de Proxmox | `AulaLectura` durante la prueba; asignación retirada al finalizar | `/nodes/pve` durante la prueba | Comprobar el acceso limitado |

Entre los roles integrados se encuentran `Administrator`, `PVEAuditor`, `PVESysAdmin` y `PVEVMUser`, que permiten separar diferentes tareas administrativas.

**Evidencias:** [14](evidencias/fase-4/14.webp) · [15](evidencias/fase-4/15.webp) · [16](evidencias/fase-4/16.webp) · [17.1](evidencias/fase-4/17.1.webp) · [17.2](evidencias/fase-4/17.2.webp) · [17.3](evidencias/fase-4/17.3.webp).

#### 3.1. Ejercicio guiado de acceso limitado

He creado `alumno-lectura` en el dominio `pve`, sin grupos y con la cuenta habilitada. He iniciado sesión en una ventana privada manteniendo la sesión de root separada. Al principio la cuenta podía autenticarse, pero no consultar el estado del nodo.

He creado el rol `AulaLectura` con el único privilegio `Sys.Audit` y le he asignado el permiso siguiente:

| Campo | Valor |
|---|---|
| Ruta | `/nodes/pve` |
| Usuario | `alumno-lectura@pve` |
| Rol | `AulaLectura` |
| Propagar | No |

Después de volver a iniciar sesión con la cuenta limitada he podido acceder al resumen del nodo. Para comprobar los permisos he utilizado estas consultas desde la sesión limitada:

```text
https://192.168.56.102:8006/api2/json/nodes/pve/status
https://192.168.56.102:8006/api2/json/nodes/pve/syslog?limit=1
```

| Situación | Prueba | Resultado previsto | Resultado obtenido | Evidencia |
|---|---|---|---|---|
| Sin ACL | Inicio de sesión | Permitido, sin consultar estado | Sesión iniciada con opciones limitadas | [19](evidencias/fase-4/19.webp) |
| Con `AulaLectura` | Consultar `status` | Permitido | JSON con datos de CPU, memoria y nodo | [23](evidencias/fase-4/23.webp) |
| Con `AulaLectura` | Consultar `syslog` | Denegado (403 esperado) | `Permission check failed (/nodes/pve, Sys.Syslog)` | [24](evidencias/fase-4/24.webp) |
| Tras retirar la ACL | Consultar `status` | Denegado (403 esperado) | `Permission check failed (/nodes/pve, Sys.Audit)` | [25](evidencias/fase-4/25.webp) |

Las capturas muestran los mensajes de autorización denegada; no muestran el código HTTP en las herramientas de desarrollo. He retirado la asignación al terminar y he mantenido la cuenta y el rol para el laboratorio. No he cambiado los privilegios de root.

**Evidencias de creación y asignación:** [18](evidencias/fase-4/18.webp) · [19](evidencias/fase-4/19.webp) · [20](evidencias/fase-4/20.webp) · [21](evidencias/fase-4/21.webp) · [22](evidencias/fase-4/22.webp).

No he realizado cambios en el firewall en esta fase. Su estado exacto no se ha verificado. La gestión se realiza mediante la red de solo anfitrión y se mantiene disponible la consola de VirtualBox para recuperación.

### 4. Ajuste del reparto de recursos

En la fase 1 el inventario mostraba un Pentium G4560, cuatro CPU lógicas, 7,6 GiB de RAM y un disco de 465,8 GiB. Actualmente el nodo muestra un Intel Core i3-12100, cuatro vCPU, 3,82 GiB de memoria utilizable y un VDI de 80 GiB. No doy por confirmado que el anfitrión actual sea el mismo del inventario inicial.

En el resumen final el nodo utiliza 1,52 GiB de RAM (40 %). El panel muestra 93,18 GiB de almacenamiento agregado porque contabiliza `local` y `copias-pi` por separado, aunque ambos comparten el mismo sistema de archivos. No es capacidad física adicional.

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---:|---:|---|---|
| Nodo Proxmox | 4 vCPU totales | 4 GiB asignados (3,82 utilizables); reserva objetivo de 2 GiB para el nodo y sobrecarga | VDI de 80 GiB; raíz de 30,87 GiB | Mantener el panel y los servicios del nodo disponibles |
| `srv-aso` | 2 vCPU | 1 GiB | 12 GiB en `local-lvm` | Servidor Linux ligero sin escritorio |
| `cli-linux` | 1 vCPU | 768 MiB | 8 GiB en `local-lvm` | Cliente Linux ligero para pruebas |
| Plantillas, ISO, copias y margen | — | Margen aproximado de 72 MiB sobre la reserva de 2 GiB | 12,75 GiB de margen en `local-lvm` y 24,65 GiB disponibles compartidos entre `local` y `copias-pi` | Evitar ocupar todo el almacenamiento y reservar espacio para ISO y copias |

Los límites de los invitados son una planificación, no máquinas ya creadas. Se han elegido sistemas ligeros para que la suma de memoria de ambos (1,75 GiB) deje aproximadamente 2,07 GiB utilizables para Proxmox y su sobrecarga. Habrá que comprobar el consumo real al arrancarlos; no se garantiza que ambos puedan ejecutar cargas elevadas simultáneamente. Si el cliente necesita escritorio o más memoria, habrá que revisar el presupuesto.

En el anfitrión, si sigue teniendo 7,6 GiB de RAM, la asignación de 4 GiB a Proxmox deja aproximadamente 3,6 GiB para el anfitrión y la sobrecarga de VirtualBox. Queda pendiente confirmar el hardware y espacio libre actuales antes de aumentar los recursos. Las vCPU son compartidas y no representan núcleos físicos reservados exclusivamente.

**Evidencia:** [22](evidencias/fase-4/22.webp) · [26](evidencias/fase-4/26.webp) (resumen del nodo; la última captura es complementaria).

### Conclusión

He comprobado los discos, los almacenamientos, el destino de las copias, la red y los permisos del nodo. El ejercicio de acceso limitado ha demostrado que se puede permitir una consulta sin conceder permisos administrativos. He actualizado la previsión de recursos para el servidor y el cliente. Quedan anotadas las limitaciones de los repositorios Enterprise, la capacidad compartida de las copias y la comprobación pendiente de recursos del anfitrión. En la siguiente fase se preparará la plantilla Linux.

Referencia: [Fase 4 del proyecto Proxmox](https://jmarlu.github.io/PI/proyecto/fase-4-configuracion/).
