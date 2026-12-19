# Filtrado de registros de seguridad y empleados con SQL

> **Nota:** Este documento corresponde a un ejercicio académico guiado del Certificado Profesional de Ciberseguridad de Google. Las tablas, registros y escenarios son simulados con fines de aprendizaje y no representan incidentes reales.

## Descripción del proyecto

En este laboratorio utilicé consultas SQL con filtros y operadores lógicos sobre dos tablas de una base de datos simulada (`log_in_attempts` y `employees`). El objetivo fue investigar actividad de autenticación potencialmente anómala (intentos fallidos fuera del horario laboral, accesos en fechas específicas e inicios de sesión originados fuera de México) e identificar grupos específicos de empleados para tareas de actualización de equipos.

---

## 1. Intentos fallidos de inicio de sesión fuera del horario laboral

Para identificar intentos de acceso ocurridos después de las 18:00 que no tuvieron éxito, consulté la tabla `log_in_attempts` combinando dos condiciones obligatorias con el operador `AND` (`success = 0` indica un intento fallido):

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

**Resultado:** La consulta devolvió **19 registros** de intentos fallidos de inicio de sesión fuera del horario laboral.

---

## 2. Intentos de inicio de sesión en fechas específicas

Para revisar los registros de autenticación ocurridos el 8 o el 9 de mayo de 2022, utilicé el operador `OR` sobre la columna `login_date`:

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08' OR login_date = '2022-05-09';
```

**Resultado:** Se recuperaron **75 registros** de intentos de inicio de sesión correspondientes a ambas fechas.

---

## 3. Intentos de inicio de sesión fuera de México

Para filtrar los accesos originados fuera de México (excluyendo posibles variaciones en cómo pudiera estar registrado el país), combiné el operador de negación `NOT` con `LIKE` y el comodín `%`:

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

**Resultado:** Se obtuvieron **144 registros** de intentos de inicio de sesión realizados desde ubicaciones distintas a México.

---

## 4. Empleados de Marketing en el edificio East

Primero inspeccioné la estructura y los valores completos de la tabla `employees`:

```sql
SELECT *
FROM employees;
```

Luego filtré a los empleados del departamento de Marketing ubicados en cualquier oficina que comenzara con `East`, combinando `AND` con `LIKE` y el comodín `%`:

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

**Resultado:** Se identificaron **7 empleados** de Marketing asignados a oficinas del edificio East.

---

## 5. Empleados de Finanzas o Ventas

Para localizar a los empleados que requerían actualización de equipos en cualquiera de estos dos departamentos, apliqué el operador `OR` especificando la columna `department` en ambas condiciones:

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

**Resultado:** La consulta devolvió **71 empleados** pertenecientes a los departamentos de Finanzas y Ventas.

---

## 6. Empleados que no pertenecen a TI

Para excluir al personal del departamento de Tecnología de la Información, utilicé el operador `NOT` junto con el operador de igualdad `=`:

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**Resultado:** Se recuperaron **161 empleados** fuera del área de TI.

---

## Resumen

A través de esta práctica apliqué filtros en SQL para extraer información puntual de registros de autenticación e inventario de empleados. Utilicé `AND` para exigir el cumplimiento simultáneo de varias condiciones, `OR` para incluir registros que cumplieran al menos una condición, y `NOT` para excluir criterios específicos. Además, empleé `LIKE` junto con el comodín `%` para buscar o descartar patrones de texto (como prefijos de país u oficina), agilizando el análisis de registros relevantes.
