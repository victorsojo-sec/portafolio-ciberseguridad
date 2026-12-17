# Laboratorio 5: Auditoría y administración de permisos de archivos en Linux

## Objetivo y contexto

En este laboratorio académico se practican comandos de Bash para revisar y modificar permisos de archivos y directorios en un entorno Linux simulado. El ejercicio utiliza el usuario `researcher2`, el grupo `research_team` y el directorio `/home/researcher2/projects`.

El propósito es aplicar el principio de mínimo privilegio: cada usuario debe tener únicamente los permisos necesarios para realizar sus tareas.

## Inspeccionar archivos y directorios

Para cambiar al directorio de trabajo y mostrar los elementos, incluidos los ocultos, se utilizan:

```bash
cd /home/researcher2/projects
ls -l
ls -la
```

En la salida de formato largo, la cadena de permisos comienza con un carácter que indica el tipo de elemento y continúa con los permisos de usuario, grupo y otros.

## Interpretar los permisos

Una cadena como `-rwxr-x---` contiene diez caracteres:

- **Primer carácter:** tipo de elemento; `d` representa un directorio y `-` un archivo regular.
- **Caracteres 2–4:** permisos del propietario (`u`).
- **Caracteres 5–7:** permisos del grupo (`g`).
- **Caracteres 8–10:** permisos de otros usuarios (`o`).

Los permisos son lectura (`r`), escritura (`w`) y ejecución (`x`). En directorios, `x` permite atravesar/acceder al directorio; `r` permite listar sus nombres y `w` permite modificar entradas, normalmente en combinación con `x`.

## Modificar permisos de archivos

El ejercicio propone retirar permisos innecesarios mediante notación simbólica de `chmod`:

```bash
chmod o-w project_k.txt
chmod g-w project_m.txt
chmod o-r project_r.txt
ls -l
```

Las letras `u`, `g` y `o` identifican propietario, grupo y otros. El operador `-` retira el permiso indicado. Después de cada cambio, se debe comprobar la salida de `ls -l`.

## Proteger un archivo oculto

Los nombres que comienzan con punto se muestran con `ls -a`. Para retirar permisos de escritura al propietario y al grupo, y lectura a otros, el ejercicio utiliza:

```bash
chmod u-w,g-w,o-r .project_x.txt
ls -la
```

La cadena final debe verificarse en la salida real; no se debe dar por hecho un resultado sin comprobarlo.

## Restringir el acceso a un directorio

Para retirar los permisos de ejecución del grupo y de otros usuarios en el directorio `drafts`, se propone:

```bash
chmod g-x,o-x drafts
ls -ld drafts
```

En un directorio, retirar `x` impide atravesarlo. Para confirmar los permisos del propio directorio es preferible `ls -ld drafts`; `ls -l` lista su contenido cuando el usuario tiene permisos suficientes.

## Aprendizaje

El laboratorio refuerza la lectura de permisos con `ls -l` y `ls -la`, el uso de `chmod` en notación simbólica y la diferencia entre permisos de archivos y directorios. La verificación posterior es esencial para confirmar que cada cambio produjo el estado esperado.

---

[← Volver al portafolio principal](./README.md)
