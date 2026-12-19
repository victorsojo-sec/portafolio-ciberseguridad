# 🌐 Laboratorio 4: Análisis de tráfico HTTP y riesgo On-Path con tcpdump

🎓 **Tipo:** Laboratorio académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Herramienta estudiada:** tcpdump

## 🎯 1. Objetivo

Practicar la identificación de consultas DNS y conexiones HTTP en una captura de tráfico, y comprender los riesgos de transmitir información sin cifrado y la evidencia necesaria para investigar una posible manipulación On-Path.

## 📝 2. Descripción del escenario

Este laboratorio académico utiliza una captura de tráfico para practicar la identificación de consultas DNS y conexiones HTTP. El escenario plantea actividad web hacia dominios de ejemplo y permite discutir los riesgos de transmitir información sin cifrado.

Los rangos IP `192.0.2.0/24` y `203.0.113.0/24` están reservados para documentación (TEST-NET); no deben interpretarse como direcciones públicas maliciosas reales.

## 📚 3. Protocolos y conceptos

- **DNS:** permite resolver nombres de dominio a direcciones IP.
- **TCP:** proporciona transporte orientado a conexión.
- **HTTP:** cuando se utiliza sin TLS, transmite los datos de aplicación sin cifrado.
- **HTTPS:** protege la comunicación HTTP mediante TLS, aportando confidencialidad e integridad en tránsito.

## 🔍 4. Observaciones del escenario

La actividad describe consultas DNS para `yummyrecipesforme.com` y `greatrecipesforme.com`, seguidas de conexiones TCP y solicitudes `GET` hacia el puerto 80.

| Observación | Qué permite concluir |
| :--- | :--- |
| Consulta DNS tipo A | El cliente solicitó la resolución del nombre consultado. |
| Conexión TCP al puerto 80 | Se estableció o intentó establecer una conexión con un servicio HTTP convencional. |
| Solicitud `GET` visible | Si el contenido HTTP aparece legible en la captura, la solicitud viajó sin cifrado TLS. |
| Cambio de dominio | Requiere contexto; por sí solo no prueba una redirección maliciosa ni un ataque On-Path. |

Para confirmar una redirección HTTP deben revisarse la respuesta del servidor y sus encabezados, por ejemplo un código 301 o 302 junto con el encabezado `Location`. Para atribuir una manipulación a un actor On-Path se necesitarían evidencias adicionales, como diferencias entre respuestas esperadas y recibidas, registros del endpoint, DNS y puntos de captura comparables.

Por tanto, el uso de HTTP sin cifrar representa un riesgo de exposición y manipulación en tránsito, pero la captura descrita no basta por sí sola para afirmar que ocurrió un ataque On-Path confirmado.

## 🛡️ 5. Medidas de mitigación recomendadas

- Habilitar HTTPS con TLS correctamente configurado y redirigir HTTP a HTTPS cuando corresponda.
- Activar HSTS en sitios compatibles para reducir conexiones futuras por HTTP.
- Validar certificados y evitar advertencias de seguridad en el navegador.
- Proteger DNS y revisar resoluciones inesperadas con registros y herramientas de diagnóstico.
- Usar MFA y contraseñas únicas como controles adicionales de seguridad de cuentas; estos controles no sustituyen el cifrado TLS.
- Conservar capturas y registros relevantes para que una investigación pueda reconstruir los hechos.

## 🧠 6. Aprendizajes

- Identificación de consultas DNS y conexiones TCP.
- Diferencias entre HTTP y HTTPS.
- Reconocimiento de información visible en tráfico sin cifrar.
- Comprensión del riesgo On-Path y de la evidencia necesaria para investigarlo.
- Distinción entre un comportamiento observado y una conclusión de ataque confirmado.

## 📌 7. Conclusión

El laboratorio ayuda a distinguir entre una conexión HTTP sin cifrar, un posible riesgo On-Path y la evidencia necesaria para confirmar una manipulación. Separar hechos observados de hipótesis evita conclusiones más fuertes que los datos disponibles.

**Nota:** Este documento describe un escenario académico y no un incidente real ni una investigación realizada en una red empresarial.

---

[⬅️ Volver al portafolio principal](./README.md)