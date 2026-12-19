# 🌐 Laboratorio 1: Diseño y segmentación segura de una red LAN

🎓 **Tipo:** Laboratorio académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🔐 **Área:** Seguridad de redes

## 🎯 1. Objetivo

Proponer una arquitectura de red de área local (LAN) que permita reducir la exposición de los equipos internos mediante la aplicación de principios de seguridad como la defensa en profundidad, la segmentación de redes y el mínimo privilegio.

## 📝 2. Descripción del escenario

Este ejercicio académico consiste en diseñar una propuesta de infraestructura LAN, identificando los principales componentes de una red y considerando diferentes controles de seguridad para proteger los dispositivos y recursos internos.

La topología contempla los siguientes elementos:

- 🌐 Conexión a Internet.
- 📡 Router.
- 🧱 Firewalls.
- 🔀 Switch.
- 📶 Punto de acceso inalámbrico (Access Point).
- 🖥️ Servidor.

El propósito es comprender cómo se relacionan estos componentes y cómo pueden implementarse medidas de seguridad para reducir posibles riesgos.

## 🗺️ 3. Diagrama de la arquitectura propuesta

El siguiente diagrama representa la topología de red utilizada como referencia para el ejercicio académico.

![Topología de red LAN](Topologia-red-lan.PNG)

## 🔐 4. Controles de seguridad considerados

### 🧱 Filtrado perimetral

- Utilizar firewalls para controlar el tráfico entrante y saliente.
- Definir reglas de acceso según los servicios necesarios.
- Aplicar una política de denegación por defecto, permitiendo únicamente las comunicaciones autorizadas.

### 🔀 Segmentación de redes

- Utilizar VLAN para separar diferentes áreas o tipos de dispositivos.
- Aplicar reglas de enrutamiento y listas de control de acceso (ACL).
- Mantener separados los equipos de administración, estaciones de trabajo, invitados y servidores.

### 🛡️ Zona desmilitarizada (DMZ)

- Considerar una DMZ o segmento dedicado para los servicios que necesiten recibir conexiones desde Internet.
- Limitar las comunicaciones entre Internet, la DMZ y la red interna.
- Permitir únicamente los flujos de tráfico necesarios.

### 📶 Seguridad inalámbrica

- Utilizar WPA2-AES o WPA3 cuando los dispositivos sean compatibles.
- Mantener la red de invitados separada de los recursos internos.
- Evitar configuraciones inalámbricas inseguras.

### 🔑 Administración segura

- Restringir el acceso administrativo a usuarios y equipos autorizados.
- Utilizar mecanismos de autenticación robustos.
- Registrar los eventos relevantes para facilitar la supervisión.

## ⚙️ 5. Recomendaciones de seguridad

- Mantener actualizados los sistemas operativos y el firmware de los dispositivos.
- Revisar periódicamente las reglas de firewall y ACL.
- Eliminar permisos y accesos innecesarios.
- Aplicar el principio de mínimo privilegio.
- Centralizar y revisar los registros de actividad.
- Documentar las comunicaciones permitidas entre los diferentes segmentos.
- Validar la configuración de seguridad antes de una posible implementación en producción.

## 🧠 6. Conocimientos adquiridos

- Diseño y arquitectura de redes LAN.
- Componentes de infraestructura de red.
- Seguridad perimetral y firewalls.
- Segmentación mediante VLAN y listas de control de acceso (ACL).
- Seguridad de redes inalámbricas.
- Defensa en profundidad y principio de mínimo privilegio.
- Fundamentos de DMZ.

## 📌 7. Conclusión

Este laboratorio permitió comprender la importancia de incorporar medidas de seguridad desde la etapa de diseño de una infraestructura de red.

También permitió identificar cómo la segmentación, el filtrado de tráfico, los controles de acceso y la supervisión pueden contribuir a reducir los riesgos de seguridad.

Uno de los principales aprendizajes fue entender que no basta con disponer de dispositivos de seguridad: también es necesario definir correctamente las reglas y las comunicaciones permitidas entre los diferentes segmentos de la red.

**Nota:** Este proyecto corresponde a una actividad académica de formación realizada en Coursera. Se trata de una propuesta conceptual y no de una implementación real en una empresa o entorno de producción.

---

[⬅️ Volver al portafolio principal](./README.md)