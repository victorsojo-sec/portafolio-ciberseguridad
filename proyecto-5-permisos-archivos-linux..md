# Permisos de archivos en Linux

## Descripción del proyecto
En este proyecto, utilicé comandos de línea de comandos de Linux en el intérprete Bash para auditar y gestionar los permisos de archivos y directorios pertenecientes al usuario `researcher2` dentro del directorio `/home/researcher2/projects`. El objetivo principal fue asegurar el acceso adecuado a la información confidencial del equipo de investigación, aplicando el principio de mínimo privilegio mediante la revisión de cadenas de permisos y la modificación controlada de accesos de lectura, escritura y ejecución para usuarios, grupos y otros.

## Verificar detalles de archivos y directorios
Para inspeccionar el contenido del directorio `/home/researcher2/projects` y verificar los permisos actuales de cada elemento, utilicé el comando `ls -l` (listado en formato largo). Para visualizar también los archivos ocultos que comienzan con un punto (`.`), utilicé el comando `ls -la`:

```bash
cd /home/researcher2/projects
ls -l
ls -la
