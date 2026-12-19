# 🚨 Laboratorio 2: Análisis de un escenario DoS (ICMP Flood) con el marco NIST

🎓 **Tipo:** Laboratorio académico simulado  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🔐 **Área:** Análisis de seguridad y respuesta a incidentes

## 🎯 1. Objetivo

Analizar un escenario académico de denegación de servicio (DoS) asociado a una posible inundación de paquetes ICMP y organizar las medidas de análisis y respuesta utilizando las funciones del NIST Cybersecurity Framework (CSF) 1.1.

## 📝 2. Descripción del escenario

El ejercicio plantea una interrupción de disponibilidad de servicios de red y un volumen inusual de solicitudes ICMP. La hipótesis del escenario es que una política perimetral inadecuada permitió tráfico excesivo.

**Alcance:** se trata de un escenario simulado proporcionado como parte de una actividad formativa. No corresponde a un incidente real atendido por mí ni a una investigación forense propia.

Para confirmar un incidente real se necesitarían, entre otros elementos, registros del firewall, métricas de ancho de banda y utilización de recursos, capturas de paquetes, una línea de tiempo y una comparación con el comportamiento normal de la red.

## 🔎 3. Análisis según NIST CSF 1.1

### 1. Identificar

- Identificar los activos y servicios que podrían estar afectados.
- Determinar el alcance y la duración mediante registros verificables.
- Revisar las reglas del firewall y la exposición de servicios ICMP.
- Tratar el ICMP Flood como una hipótesis del escenario hasta corroborarla con evidencias.

### 2. Proteger

- Aplicar reglas de firewall restrictivas y documentadas.
- Limitar la tasa de tráfico ICMP cuando sea apropiado para la operación.
- Aplicar filtrado de origen y medidas anti-spoofing compatibles con la infraestructura.
- Mantener los sistemas actualizados y reducir los servicios expuestos innecesariamente.

### 3. Detectar

- Establecer una línea base del tráfico normal.
- Supervisar picos de paquetes, ancho de banda, latencia y disponibilidad.
- Correlacionar alertas con registros de firewall, IDS/IPS y herramientas SIEM, si están disponibles.

### 4. Responder

- Validar la alerta y determinar qué servicios están afectados.
- Aplicar medidas de contención proporcionales, evitando bloquear tráfico legítimo sin evaluación.
- Escalar el caso según el procedimiento de respuesta y conservar registros relevantes.
- Documentar decisiones, evidencias y comunicaciones.

### 5. Recuperar

- Restaurar los servicios de forma controlada una vez mitigada la causa.
- Comprobar disponibilidad y funcionamiento desde distintas ubicaciones o segmentos.
- Vigilar posibles recurrencias y documentar las lecciones aprendidas.

## 🧠 4. Aprendizajes

Este ejercicio permitió reforzar conocimientos sobre:

- Disponibilidad y ataques de denegación de servicio.
- Tráfico ICMP y controles de filtrado perimetral.
- Identificación y análisis de posibles eventos de seguridad.
- Supervisión de métricas y revisión de registros.
- Organización de actividades de respuesta mediante NIST CSF 1.1.
- Diferencia entre una hipótesis y un incidente confirmado.

## 📌 5. Conclusión

El ejercicio muestra cómo organizar el análisis y la respuesta ante un posible DoS usando las cinco funciones de NIST CSF 1.1: Identificar, Proteger, Detectar, Responder y Recuperar.

Las medidas descritas son recomendaciones para el escenario académico y no acciones ejecutadas en una red real. El análisis también destaca la importancia de reunir evidencias antes de confirmar la causa de una interrupción.

---

[⬅️ Volver al portafolio principal](./README.md)