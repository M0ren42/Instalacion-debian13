# Instalación de Debian 13 en dos máquinas virtuales (Proxmox)
 
## MV 3: instalación con entorno gráfico 

### Paso 1
1. Para la configuración de la instalación de interfaces de red seleccionó la primera (ens18) 
![Paso 1](capturas/1CON.png)
### Paso 2
2. En el método de partición elijo el **“guiado- utilizar todo el disco”** para que el instalador prepare el disco de forma automática. 
![Paso 2](capturas/2CON.png)
### Paso 3
3. En el esquema de particionado elijo **“todos los ficheros en una partición”**, la recomendada para novatos. 
![Paso 3](capturas/3CON.png)
### Paso 4
4. En el Resumen de particiones el instalador crea una partición principal ext4 de 24,4 GB montada en / y una de intercambio (swap) de 1,4 GB.
![Paso 4](capturas/4CON.png)
### Paso 5
5. En la confirmación de cambios acepto el formateo de las particiones y borrar los datos del disco.
![Paso 5](capturas/5CON.png)
### Paso 6
6. Para Analizar medios adicionales marco **"no"** al instalar desde un DVD de Debian.
![Paso 6](capturas/6CON.png)
### Paso 7 
7. para la Réplica de red marco **"no"** y se instala solo con los paquetes del DVD sin usar el repositorio del internet. 
![Paso 7](capturas/7CON.png)
### Paso 8
8. Para la Selección de programas marco el entorno de escritorio Xfce (uno de los más ligeros), y SSH server y Utilidades estándar del sistema. 
![Paso 8](capturas/8CON.png)
### Paso 9
9. Al instalar GRUB marco **"sí"** para instalar el cargador de arranque GRUB en la unidad principal (ya que es el único sistema operativo de la máquina). 
![Paso 9](capturas/9CON.png)
### Paso 10
10. Selecciono el disco /dev/sda para instalar GRUB, que es el disco de la máquina virtual. 
![Paso 10](capturas/10CON.png)
### Paso 11
11. La instalación ya ha terminado y la máquina arranca, tenemos ya la Pantalla de inicio de sesión, donde se introduce la contraseña y el usuario (previamente creada en la instalación).
![Paso 11](capturas/11CON.png)
### Paso 12
12. La instalación ya ha terminado y la máquina arranca, tenemos ya la Pantalla de inicio de sesión, donde se introduce la contraseña y el usuario (posteriormente creada en la instalación). 
![Paso 12](capturas/12CON.png)

### Partes delicadas:
**Disco y particionado.** Elegí el modo guiado con todo el disco y una sola partición porque es un disco virtual nuevo y no tiene datos. Es la opción más sencilla. Si eligiera un disco equivocado o con datos, se borrarían al confirmar y no se podrían recuperar. Por eso es importante revisar el resumen antes de aceptar. El inconveniente de usar una sola partición es que, si se llena (por ejemplo, por los logs), se llenaría todo el sistema.
**Red.** Elegí la primera interfaz (ens18) como principal porque es la que utiliza la máquina para conectarse a la red. Si eligiera una interfaz sin conexión, no podría actualizarse ni conectarse por SSH.
**Medios adicionales y réplica en red.** Elegí «No» en ambas opciones porque no tengo otros medios de instalación y así no dependo de internet. El inconveniente es que los paquetes del DVD pueden estar desactualizados y tendré que actualizarlos después.
**Selección de software.** Seleccioné Xfce, SSH server y Utilidades estándar. Xfce es un escritorio ligero, adecuado para una máquina virtual con pocos recursos. SSH server es necesario para conectarme de forma remota. Si no lo instalara, tendría que hacerlo manualmente después. Las utilidades estándar incluyen herramientas básicas del sistema.
**GRUB.** Lo instalé en /dev/sda porque es el único sistema operativo de la máquina. Si no se instala o se elige un dispositivo incorrecto, la máquina no podría arrancar.
## MV 2: instalación sin entorno gráfico  

### Paso 1
1. Para la configuración de la instalación de interfaces de red seleccionó la primera (ens18).
![Paso 1](capturas/1SIN.png)
### Paso 2
2. En el método de partición elijo el **“guiado- utilizar todo el disco”** para que el instalador prepare el disco de forma automática.
![Paso 2](capturas/2SIN.png)
### Paso 3
3. En la selección de disco elijo el disco de la máquina virtual (SCSI1 (0,0,0) (sda) - 25.8 GB).
![Paso 3](capturas/3SIN.png)
### Paso 4
4 En el esquema de particionado elijo **“todos los ficheros en una partición”**, la recomendada para novatos.
![Paso 4](capturas/4SIN.png)
### Paso 5
5 En el Resumen de particiones el instalador crea una partición principal ext4 de 24,4 GB montada en / y una de intercambio (swap) de 1,4 GB.
![Paso 5](capturas/5SIN.png)
### Paso 6
6 En la confirmación de cambios acepto el formateo de las particiones y borrar los datos del disco. 
![Paso 6](capturas/6SIN.png)
### Paso 7
7 Para Analizar medios adicionales marco **"no"**  al instalar desde un DVD de Debian.
![Paso 7](capturas/7SIN.png)
### Paso 8
8 para la Réplica de red marco **"no"** y se instala solo con los paquetes del DVD sin usar el repositorio del internet.
![Paso 8](capturas/8SIN.png)
### Paso 9
Para la Selección de programas esta vez no marco el entorno de escritorio Xfce ya que no queremos entorno gráfico, mientras que si dejo marcado SSH server y Utilidades estándar del sistema.
![Paso 9](capturas/9SIN.png)
### Paso 10
10 Al instalar GRUB marco **"sí"** para instalar el cargador de arranque GRUB en la unidad principal (ya que es el único sistema operativo de la máquina).
![Paso 10](capturas/10SIN.png)
### Paso 11
11. Selecciono el disco /dev/sda para instalar GRUB, que es el disco de la máquina virtual.
![Paso 11](capturas/11SIN.png)
### Paso 12
12. Al terminar la instalación ya arranca la máquina virtual pero sin entorno gráfico, y se ve en la captura cómo introduzco el usuario y la contraseña.
![Paso 12](capturas/12SIN.png)

Partes delicadas:
**Disco y particionado.** El instalador me pidió seleccionar el disco manualmente: SCSI1 (0,0,0) (sda) de 25,8 GB. Es importante elegir correctamente, ya que, si hubiera varios discos y seleccionara el equivocado, se borrarían sus datos. El resto de las opciones son iguales que en la MV 3 y tienen los mismos riesgos.
**Red, medios adicionales, réplica y GRUB.** Tomé las mismas decisiones que en la MV 3, por lo que los riesgos y las consecuencias también son los mismos.
**Selección de software.** Esta es la principal diferencia respecto a la MV 3. No seleccioné ningún entorno de escritorio y dejé únicamente SSH server y Utilidades estándar. Un servidor no necesita escritorio, por lo que así consume menos memoria y espacio en disco, y tiene menos programas expuestos a posibles ataques. Si hubiera instalado un escritorio, el servidor consumiría más recursos sin necesidad. Si no hubiera instalado SSH server, no podría administrarlo de forma remota ni conectarme desde la MV 3.

## Comprobación final 

### 1. Estado del servicio SSH
Con **“systemctl status ssh”** compruebo que el servicio SSH está activo (active (running)) y habilitado (enabled) en las dos máquinas, así que arranca solo al encender.
	
![SALIDAMV3](capturas/SSHCON.png)
![SALIDAMV1](capturas/SSHSIN.png)

### 2. Problema: la MV3 no tenía red
Al probar la conexión con **“ssh-copy-id”** apareció el error **“Network is unreachable”**. Con **“ip -br addr”** vi que las interfaces estaban activas (UP) pero la MV 3 no tenía dirección IP, y por eso no podía llegar a la MV 2.

La solución fue activar la conexión de red con **“nmcli device connect ens18”**. Mi usuario no estaba en el grupo **“sudo”** porque en la instalación puse contraseña al root, así que ese el comando como root con **“su-”**. Después volví a mi usuario con **“exit”**, con la IP ya asignada, la MV 3 se comunicaba con la MV 2

![SALIDAMV3](capturas/KEYGENCON.png)
![SALIDAMV3](capturas/NOKEYCON.png)
![SALIDAMV3](capturas/DEVICESTATUSCON.png)
![SALIDAMV3](capturas/PINGCON.png)

### 3. Clave SSH y conexión de la MV 3 y la MV 2
Desde la MV 3 hago lo siguiente:
Creó el par de claves con **“ssh-keygen -t ed25519”** la privada se queda en la MV 3 y la pública se puede compartir.
Copio la clave pública a la MV 2 con **“ssh-copy-id”** (y se escribe la contraseña esta única vez).
**“ssh”** conecta con la MV2 sin pedir contraseña, porque la mv 2 reconoce la clave, con **“hostname -I”** compruebo que estoy dentro de la MV 2.

![SALIDAMV3](capturas/KEYADDEDCON.png)
![SALIDAMV3](capturas/HOSTNAMECON.png)
