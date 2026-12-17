# Laboratorio 2: Análisis de un escenario DoS (ICMP Flood) con el marco NIST

## Contexto del ejercicio

Este documento describe un escenario académico simulado de denegación de servicio (DoS) por una supuesta inundación de paquetes ICMP. El caso plantea una interrupción de disponibilidad y un firewall perimetral con reglas insuficientes.

**Alcance:** es un análisis de un escenario proporcionado en una actividad formativa; no corresponde a un incidente real atendido por mí ni a una investigación forense propia.

## Resumen del escenario

La situación propuesta describe pérdida de disponibilidad de servicios de red y un volumen inusual de solicitudes ICMP. La hipótesis del ejercicio es que una política perimetral inadecuada permitió tráfico excesivo.

Para confirmar un incidente real se necesitarían, entre otros elementos, registros del firewall, métricas de ancho de banda y utilización de recursos, capturas de paquetes, línea de tiempo y comparación con una línea base normal.

## Análisis organizado según NIST CSF 1.1

### 1. Identificar
- Identificar los activos y servicios afectados.
- Determinar el alcance y la duración a partir de registros verificables.
- Revisar las reglas del firewall y la exposición de servicios ICMP.
- Tratar el ICMP Flood como hipótesis del escenario hasta corroborarlo con evidencias.

### 2. Proteger
- Aplicar reglas de firewall restrictivas y documentadas.
- Limitar la tasa de tráfico ICMP cuando sea apropiado para la operación.
- Aplicar filtrado de origen y medidas anti-spoofing compatibles con la infraestructura.
- Mantener los sistemas actualizados y reducir servicios expuestos innecesariamente.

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
- Vigilar posibles recurrencias y documentar lecciones aprendidas.

## Conclusión

El ejercicio muestra cómo organizar el análisis y la respuesta ante un posible DoS usando las cinco funciones de NIST CSF 1.1: Identificar, Proteger, Detectar, Responder y Recuperar. Las medidas descritas son recomendaciones para el escenario, no acciones ejecutadas en una red real.

---

[← Volver al portafolio principal](./README.md)
