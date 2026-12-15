# Instalación de Debian 13 en máquina virtual sin entorno gráfico

## 1. Paso 1
![Paso 1](imagenes/1SIN.png)

[1. Para la configuración de la instalación de interfaces de red seleccionó la primera (ens18)]

## 2. Paso 2
![Paso 2](imagenes/2SIN.png)

[2. En el método de partición elijo el “guiado- utilizar todo el disco” para que el instalador prepare el disco de forma automática.]

## 3. Paso 3
![Paso 3](imagenes/3SIN.png)

[3. En la selección de disco elijo el disco de la máquina virtual (SCSI1 (0,0,0) (sda) - 25.8 GB).]

## 4. Paso 4
![Paso 4](imagenes/4SIN.png)

[4 En el esquema de particionado elijo “todos los ficheros en una partición”, la recomendada para novatos.]

## 5. Paso 5
![Paso 5](imagenes/5SIN.png)

[5 En el Resumen de particiones el instalador crea una partición principal ext4 de 24,4 GB montada en / y una de intercambio (swap) de 1,4 GB.]

## 6. Paso 6
![Paso 6](imagenes/6SIN.png)

[6 En la confirmación de cambios acepto el formateo de las particiones y borrar los datos del disco.]

## 7. Paso 7
![Paso 7](imagenes/7SIN.png)

[7 Para Analizar medios adicionales marco "no"  al instalar desde un DVD de Debian.]

## 8. Paso 8
![Paso 8](imagenes/8SIN.png)

[8 para la Replica de red marco "no" y se instala solo con los paquetes del DVD sin usar el repositorio del internet.]

## 9. Paso 9
![Paso 9](imagenes/9SIN.png)

[9 para la Selección de programas esta vez no marco el entorno de escritorio Xfce ya que no queremos entorno gráfico, mientras que si dejo marcado SSH server y Utilidades estándar del sistema.]

## 10. Paso 10
![Paso 10](imagenes/10SIN.png)

[10. Al instalar GRUB marco "sí" para instalar el cargador de arranque GRUB en la unidad principal (ya que es el único sistema operativo de la máquina).]

## 11. Paso 11
![Paso 11](imagenes/11SIN.png)

[11. Selecciono el disco /dev/sda para instalar GRUB, que es el disco de la máquina virtual.]

## 12. Paso 12
![Paso 12](imagenes/12SIN.png)

[12. Al terminar la instalación ya arranca la máquina virtual pero sin entorno gráfico, y se ve en la captura cómo introduzco el usuario y la contraseña]
