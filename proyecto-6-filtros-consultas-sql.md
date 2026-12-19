# 🗄️ Laboratorio 6: Filtrado de registros de seguridad y empleados con SQL

🎓 **Tipo:** Laboratorio académico guiado  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Tecnología:** SQL

> **Nota:** Las tablas, registros y escenarios de este ejercicio son simulados con fines de aprendizaje. No representan incidentes reales ni datos de una empresa.

## 🎯 1. Objetivo

Practicar consultas SQL con filtros y operadores lógicos sobre dos tablas de una base de datos simulada: `log_in_attempts` y `employees`. El objetivo es localizar registros de autenticación que cumplan determinadas condiciones e identificar grupos de empleados según su departamento y ubicación.

## 🔎 2. Consultas de registros de autenticación

### 1. Intentos fallidos fuera del horario laboral

Para identificar intentos de acceso ocurridos después de las 18:00 que no tuvieron éxito, se combinan dos condiciones con el operador `AND`. En este ejercicio, `success = 0` representa un intento fallido.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

**Resultado indicado en la actividad:** 19 registros.

### 2. Intentos de inicio de sesión en fechas específicas

Para revisar los registros correspondientes al 8 o al 9 de mayo de 2022, se utiliza el operador `OR`:

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08' OR login_date = '2022-05-09';
```

**Resultado indicado en la actividad:** 75 registros.

### 3. Intentos de inicio de sesión fuera de México

Para filtrar los accesos cuyo país no comienza con el prefijo `MEX`, se combina `NOT` con `LIKE` y el comodín `%`:

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

**Resultado indicado en la actividad:** 144 registros.

## 👥 3. Consultas de información de empleados

### 4. Empleados de Marketing en el edificio East

Primero se puede inspeccionar la tabla de empleados:

```sql
SELECT *
FROM employees;
```

Luego se filtra el departamento Marketing y las oficinas cuyo nombre comienza con `East`:

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

**Resultado indicado en la actividad:** 7 empleados.

### 5. Empleados de Finanzas o Ventas

Para localizar empleados de cualquiera de estos dos departamentos, se utiliza `OR`:

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

**Resultado indicado en la actividad:** 71 empleados.

### 6. Empleados que no pertenecen a TI

Para excluir al personal del departamento de Tecnología de la Información, se utiliza `NOT`:

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**Resultado indicado en la actividad:** 161 empleados.

## 📊 4. Resumen de operadores SQL utilizados

| Operador | Función | Aplicación en el ejercicio |
| --- | --- | --- |
| `AND` | Exige que se cumplan todas las condiciones. | Intentos fallidos después de las 18:00. |
| `OR` | Acepta registros que cumplan al menos una condición. | Fechas específicas y departamentos. |
| `NOT` | Niega una condición. | Excluir registros de México o empleados de TI. |
| `LIKE` | Busca coincidencias con un patrón de texto. | Prefijos de país y oficina. |
| `%` | Representa cero o más caracteres en un patrón `LIKE`. | Buscar valores que comienzan con un texto. |

## 🧠 5. Aprendizajes

- Consultar tablas mediante `SELECT`.
- Filtrar registros con `WHERE`.
- Combinar condiciones con `AND` y `OR`.
- Excluir resultados mediante `NOT`.
- Buscar patrones de texto con `LIKE` y el comodín `%`.
- Aplicar consultas SQL a registros de autenticación y datos de empleados.

## 📌 6. Conclusión

Esta práctica permitió reforzar el uso de consultas SQL para extraer información específica de conjuntos de datos. Los filtros y operadores lógicos facilitan la búsqueda de registros relevantes, una habilidad útil para tareas de análisis y revisión de información en contextos de seguridad.

**Nota:** Los resultados numéricos corresponden a los indicados en la actividad académica guiada y no a una investigación sobre registros reales de una organización.

---

[⬅️ Volver al portafolio principal](./README.md)