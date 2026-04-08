# Comandos de Linux

## Busqueda de archivos y dentro de ellos

### grep:

Busqueda de texto dentro de un archivo llamado "usuarios.txt"

grep admin usuarios.txt

### find:

Busqueda de archivo llamado "archivo.txt"

find / -name "archivo.txt" 2>/dev/null

Al colocar el 1> se utiliza para los datos normales o exitos
Al colocar el 2> se utiliza para los errores

## Escalada de privilegios en Linux

## creacion de usuarios

Los comandos mas comunes para la creacion de usuarios son:

adduser [nombre] -> que es el mas completo
useradd [nombre] -> que es el mas basico


### Sudo:

Busqueda de archivos que se pueden ejecutar como sudo

sudo -l