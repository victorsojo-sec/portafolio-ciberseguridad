# Laboratorio 1: Diseño y segmentación segura de una red LAN

## Objetivo y contexto

Este ejercicio académico del Certificado Profesional de Ciberseguridad de Google consiste en proponer una arquitectura de red de área local (LAN) que reduzca la exposición de los equipos internos y aplique los principios de defensa en profundidad y mínimo privilegio.

**Alcance:** se documenta una propuesta de diseño; no se afirma que la infraestructura haya sido desplegada o probada en una red de producción.

## Diagrama de referencia

![Topología de Red LAN](Topologia-red-lan.PNG)

## Propuesta de arquitectura

La topología del ejercicio contempla conexiones a Internet, router, firewalls, switch, punto de acceso inalámbrico y un servidor. La ubicación de cada dispositivo debe acompañarse de reglas explícitas: conectar un servidor al router, por sí solo, no garantiza que esté aislado ni que se encuentre en una DMZ.

### Controles considerados

1. **Filtrado perimetral:** colocar un firewall entre la conexión externa y la red de la organización. Definir reglas de entrada y salida según los servicios necesarios, con denegación por defecto.
2. **Separación de redes:** utilizar VLAN y reglas de enrutamiento/ACL para separar estaciones de trabajo, administración, invitados y servidores.
3. **Zona para servicios públicos:** si el servidor debe recibir conexiones desde Internet, ubicarlo en una DMZ o segmento dedicado. Permitir únicamente los flujos requeridos entre Internet, DMZ y red interna.
4. **Red inalámbrica:** configurar WPA2-AES o, preferiblemente cuando los equipos lo soporten, WPA3. Mantener la red de invitados separada de los recursos internos.
5. **Administración segura:** restringir el acceso administrativo a equipos y cuentas autorizados, usar autenticación robusta y registrar los eventos relevantes.

## Recomendaciones de endurecimiento

- Mantener firmware y sistemas actualizados.
- Revisar periódicamente reglas de firewall y ACL, eliminando permisos innecesarios.
- Aplicar el principio de mínimo privilegio a usuarios, dispositivos y servicios.
- Centralizar y revisar registros para facilitar la detección de actividad inusual.
- Documentar el flujo permitido entre cada segmento y validar la configuración antes de ponerla en producción.

## Aprendizaje

El ejercicio permite relacionar la segmentación, la defensa en profundidad y el filtrado de tráfico con el diseño de una LAN más segura. Una arquitectura es tan efectiva como las reglas que controlan las comunicaciones entre sus zonas.

---

[← Volver al portafolio principal](./README.md)
