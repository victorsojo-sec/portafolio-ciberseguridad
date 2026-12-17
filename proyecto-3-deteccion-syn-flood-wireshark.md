# Laboratorio 3: Análisis de tráfico TCP y posible SYN Flood con Wireshark

## Contexto del ejercicio

En el escenario académico se revisa una captura de tráfico asociada a reportes de errores de tiempo de espera al acceder a una página web. El ejercicio propone investigar si existe un patrón compatible con una inundación TCP SYN.

Las direcciones IP que comienzan por `192.0.2.0/24`, `198.51.100.0/24` y `203.0.113.0/24` pertenecen a rangos reservados para documentación (TEST-NET); no identifican por sí mismas sistemas públicos reales.

## Conceptos revisados

Una conexión TCP suele comenzar con el saludo de tres vías:

1. **SYN:** el cliente solicita iniciar una conexión.
2. **SYN-ACK:** el servidor responde.
3. **ACK:** el cliente confirma y la conexión queda establecida.

Una cantidad inusual de solicitudes SYN que no completan el intercambio puede ser indicio de un SYN Flood. Sin embargo, el patrón también puede tener otras causas y debe analizarse en contexto.

## Observaciones de la captura de laboratorio

La actividad describe tráfico TCP hacia el puerto 443 del servidor de ejemplo `192.0.2.1` y una secuencia repetitiva de paquetes SYN desde `203.0.113.0`. También se muestran conexiones de ejemplo que completan el saludo TCP y solicitudes web asociadas a respuestas satisfactorias o errores de tiempo de espera.

| Elemento observado | Interpretación prudente |
| :--- | :--- |
| Solicitudes SYN repetidas | Patrón que merece investigación; no confirma por sí solo un ataque. |
| Ausencia de ACK final en algunos flujos | Puede indicar conexiones incompletas; se debe verificar la secuencia completa y posibles retransmisiones. |
| Respuestas RST, ACK | Indican que una conexión fue reiniciada o rechazada; no demuestran por sí solas saturación. |
| Error HTTP 504 | Señala que una puerta de enlace o proxy no recibió una respuesta a tiempo; no demuestra que la causa sea un SYN Flood. |

La cantidad de paquetes observados, incluso si la actividad menciona 140 SYN, no demuestra por sí sola que se haya agotado la cola SYN ni que eso haya causado los errores 504. Para sostener esa conclusión harían falta métricas del servidor, estado de la cola de conexiones, secuencias completas y correlación temporal con los errores.

Además, al estar indicado el puerto 443, no debe describirse el contenido de la sesión como HTTP en claro sin comprobar primero si existe TLS y qué información permite ver la captura.

## Recomendaciones de investigación y mitigación

- Examinar flujos TCP completos, retransmisiones y proporción de conexiones que no completan el saludo.
- Correlacionar la captura con métricas del servidor, balanceador y firewall.
- Considerar SYN cookies y ajustes de la cola/backlog según la plataforma y las pruebas.
- Aplicar límites de tasa y filtrado con cuidado para no afectar a clientes legítimos.
- Documentar la línea de tiempo y conservar la captura original para análisis reproducible.

## Aprendizaje

Este laboratorio permite practicar la lectura del saludo TCP y reconocer indicadores que pueden justificar una investigación. Una conclusión de incidente debe apoyarse en varias fuentes de evidencia y distinguir claramente entre observación, hipótesis y causa confirmada.

---

[← Volver al portafolio principal](./README.md)
