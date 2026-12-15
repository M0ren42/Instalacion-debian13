# Instalación de Debian 13 en máquina virtual con entorno gráfico

## 1. Paso 1
![Paso 1](imagenes/1CON.png)

[1. Para la configuración de la instalación de interfaces de red seleccionó la primera (ens18)]

## 2. Paso 2
![Paso 2](imagenes/2CON.png)

[2. En el método de partición elijo el “guiado- utilizar todo el disco” para que el instalador prepare el disco de forma automática.]

## 3. Paso 3
![Paso 3](imagenes/3CON.png)

[3. En el esquema de particionado elijo “todos los ficheros en una partición”, la recomendada para novatos.]

## 4. Paso 4
![Paso 4](imagenes/4CON.png)

[4. En el Resumen de particiones el instalador crea una partición principal ext4 de 24,4 GB montada en / y una de intercambio (swap) de 1,4 GB.]

## 5. Paso 5
![Paso 5](imagenes/5CON.png)

[5. En la confirmación de cambios acepto el formateo de las particiones y borrar los datos del disco. ]

## 6. Paso 6
![Paso 6](imagenes/6CON.png)

[6. Para Analizar medios adicionales marco "no"  al instalar desde un DVD de Debian.]

## 7. Paso 7
![Paso 7](imagenes/7CON.png)

[7. para la Replica de red marco "no" y se instala solo con los paquetes del DVD sin usar el repositorio del internet.]

## 8. Paso 8
![Paso 8](imagenes/8CON.png)

[8. para la Selección de programas marco el entorno de escritorio Xfce (el que menos pesa), y SSH server y Utilidades estándar del sistema.]

## 9. Paso 9
![Paso 9](imagenes/9CON.png)

[9. Al instalar GRUB marco "sí" para instalar el cargador de arranque GRUB en la unidad principal (ya que es el único sistema operativo de la máquina).]

## 10. Paso 10
![Paso 10](imagenes/10CON.png)

[10. Selecciono el disco /dev/sda para instalar GRUB, que es el disco de la máquina virtual.]

## 11. Paso 11
![Paso 11](imagenes/11CON.png)

[11. La instalación ya ha terminado y la máquina arranca, tenemos ya la Pantalla de inicio de sesión, donde se introduce la contraseña y el usuario (posteriormente creada en la instalación) ]

## 12. Paso 12
![Paso 12](imagenes/12CON.png)

[12. Se inicia sesión y ya tenemos el escritorio XFCE, compruebo un poco el escritorio abriendo el explorador de archivos y Firefox. el explorador muestra el disco y el DVD de Debian 18.8.0.]

