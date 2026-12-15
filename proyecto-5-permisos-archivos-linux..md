# Permisos de archivos en Linux

## Descripción del proyecto
En este proyecto, utilicé comandos de línea de comandos de Linux en el intérprete Bash para auditar y gestionar los permisos de archivos y directorios pertenecientes al usuario `researcher2` dentro del directorio `/home/researcher2/projects`. El objetivo principal fue asegurar el acceso adecuado a la información confidencial del equipo de investigación, aplicando el principio de mínimo privilegio mediante la revisión de cadenas de permisos y la modificación controlada de accesos de lectura, escritura y ejecución para usuarios, grupos y otros.

## Verificar detalles de archivos y directorios
Para inspeccionar el contenido del directorio `/home/researcher2/projects` y verificar los permisos actuales de cada elemento, utilicé el comando `ls -l` (listado en formato largo). Para visualizar también los archivos ocultos que comienzan con un punto (`.`), utilicé el comando `ls -la`:

```bash
cd /home/researcher2/projects
ls -l
ls -la
```

Con estos comandos comprobé los propietarios (`researcher2`), el grupo asignado (`research_team`) y las cadenas de permisos iniciales de los archivos y subdirectorios, identificando el archivo oculto `.project_x.txt` y el directorio `drafts`.

## Describir la cadena de permisos
La salida de `ls -la` muestra una cadena de 10 caracteres al inicio de cada línea que define el tipo de elemento y sus permisos de acceso:

* **Primer carácter:** Indica el tipo de elemento. Una `d` señala que es un directorio (como `drafts`), mientras que un guion `-` indica que se trata de un archivo regular (como `project_k.txt` o `.project_x.txt`).
* **Caracteres 2 al 4 (Usuario / `u`):** Representan los permisos del propietario del archivo (`researcher2`), en el orden lectura (`r`), escritura (`w`) y ejecución (`x`).
* **Caracteres 5 al 7 (Grupo / `g`):** Indican los permisos asignados a los miembros del grupo (`research_team`).
* **Caracteres 8 al 10 (Otros / `o`):** Muestran los permisos para el resto de los usuarios del sistema. Un guion `-` en cualquier posición indica que ese permiso específico no está concedido.

## Cambiar permisos de archivos
Al revisar los permisos de los archivos dentro de `projects`, identifiqué que ciertos archivos tenían permisos de escritura o lectura excesivos para el grupo (`g`) o para otros usuarios (`o`). Para restringir el acceso no autorizado y proteger la integridad de los datos, utilicé el comando `chmod` en modo simbólico:

```bash
chmod o-w project_k.txt
chmod g-w project_m.txt
chmod o-r project_r.txt
ls -l
```

Con el operador `-` revoqué los permisos innecesarios y verifiqué con `ls -l` que las cadenas de permisos reflejaran las restricciones aplicadas.

## Cambiar permisos de archivos en un archivo oculto
Al ejecutar `ls -la`, identifiqué el archivo oculto `.project_x.txt`, el cual se encontraba archivado y no debía ser modificado ni leído por usuarios externos, conservando únicamente permisos de lectura para el propietario y el grupo según la política del equipo. Para ajustar sus permisos de forma segura, ejecuté:

```bash
chmod u-w,g-w,o-r .project_x.txt
ls -la
```

Verifiqué con `ls -la` que el archivo oculto quedara protegido contra modificaciones accidentales (`-r--r-----`).

## Cambiar permisos de directorios
Finalmente, revisé el subdirectorio `drafts` dentro de `/home/researcher2/projects`. La política de seguridad establecía que únicamente el usuario propietario (`researcher2`) debía tener acceso para entrar y listar el contenido de `drafts`, por lo que ni el grupo (`research_team`) ni otros usuarios debían contar con permiso de ejecución (`x`) sobre dicha carpeta. Estando ubicado en `/home/researcher2/projects`, ejecuté:

```bash
chmod g-x,o-x drafts
ls -l
```

Al verificar con `ls -l`, confirmé que el directorio `drafts` quedó con permisos `drwx------`, garantizando que solo `researcher2` pueda acceder a su contenido.

## Resumen
A través de este ejercicio práctico en Linux, consolidé el uso de `ls -l` y `ls -la` para auditar cadenas de permisos de 10 caracteres, identificar archivos ocultos y detectar configuraciones de acceso inseguras. Mediante el comando `chmod` con notación simbólica (`u`, `g`, `o` y los operadores `+` / `-`), apliqué el principio de mínimo privilegio tanto en archivos regulares y ocultos como en directorios confidenciales, asegurando que cada recurso sea accesible únicamente por los usuarios autorizados.

---

[← Volver al Portafolio Principal](./README.md)
