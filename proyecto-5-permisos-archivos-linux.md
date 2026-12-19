# 💻 Laboratorio 5: Auditoría y administración de permisos de archivos en Linux

🎓 **Tipo:** Laboratorio académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Entorno:** Linux y terminal Bash

## 🎯 1. Objetivo

Practicar comandos de Bash para inspeccionar y modificar permisos de archivos y directorios en un entorno Linux simulado, aplicando el principio de mínimo privilegio.

## 📝 2. Descripción del escenario

El ejercicio utiliza el usuario `researcher2`, el grupo `research_team` y el directorio `/home/researcher2/projects`. El propósito es comprender cómo se asignan los permisos y cómo retirar accesos que no sean necesarios.

**Alcance:** las rutas, usuarios y archivos corresponden al entorno académico simulado de la actividad; no representan una auditoría de sistemas de una empresa.

## 🔎 3. Inspección de archivos y directorios

Para cambiar al directorio de trabajo y mostrar sus elementos, incluidos los ocultos, se utilizan:

```bash
cd /home/researcher2/projects
ls -l
ls -la
```

En la salida de formato largo, la cadena de permisos comienza con un carácter que indica el tipo de elemento y continúa con los permisos de propietario, grupo y otros usuarios.

## 📚 4. Interpretación de permisos

Una cadena como `-rwxr-x---` contiene diez caracteres:

- **Primer carácter:** tipo de elemento; `d` representa un directorio y `-` un archivo regular.
- **Caracteres 2–4:** permisos del propietario (`u`).
- **Caracteres 5–7:** permisos del grupo (`g`).
- **Caracteres 8–10:** permisos de otros usuarios (`o`).

Los permisos son lectura (`r`), escritura (`w`) y ejecución (`x`). En directorios, `x` permite atravesar o acceder al directorio; `r` permite listar sus nombres y `w` permite modificar entradas, normalmente en combinación con `x`.

## ⚙️ 5. Modificación de permisos

El ejercicio propone retirar permisos innecesarios mediante la notación simbólica de `chmod`:

```bash
chmod o-w project_k.txt
chmod g-w project_m.txt
chmod o-r project_r.txt
ls -l
```

Las letras `u`, `g` y `o` identifican propietario, grupo y otros. El operador `-` retira el permiso indicado. Después de cada cambio, se debe comprobar la salida de `ls -l`.

### 🔒 Protección de un archivo oculto

Los nombres que comienzan con punto se muestran con `ls -a`. Para retirar permisos de escritura al propietario y al grupo, y lectura a otros, el ejercicio utiliza:

```bash
chmod u-w,g-w,o-r .project_x.txt
ls -la
```

La cadena final debe verificarse en la salida real; no se debe dar por hecho un resultado sin comprobarlo.

### 📁 Restricción de acceso a un directorio

Para retirar los permisos de ejecución del grupo y de otros usuarios en el directorio `drafts`, se propone:

```bash
chmod g-x,o-x drafts
ls -ld drafts
```

En un directorio, retirar `x` impide atravesarlo. Para confirmar los permisos del propio directorio es preferible `ls -ld drafts`; `ls -l` lista su contenido cuando el usuario tiene permisos suficientes.

## 🧠 6. Aprendizajes

- Uso de `ls -l` y `ls -la` para inspeccionar permisos.
- Interpretación de permisos de propietario, grupo y otros.
- Modificación de permisos con `chmod` en notación simbólica.
- Diferencias entre permisos aplicados a archivos y directorios.
- Aplicación del principio de mínimo privilegio.
- Importancia de verificar los cambios realizados.

## 📌 7. Conclusión

El laboratorio refuerza la lectura de permisos con comandos de Linux y la administración de accesos mediante `chmod`. También permite comprender que los permisos de directorios tienen efectos distintos a los de los archivos y que la verificación posterior es esencial para confirmar que cada cambio produjo el estado esperado.

**Nota:** Este proyecto corresponde a una práctica académica realizada en un entorno Linux simulado como parte de la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)