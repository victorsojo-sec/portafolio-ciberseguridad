# 🛡️ Análisis de Incidente de Seguridad: Ataque DoS (Inundación ICMP) bajo el Marco NIST

## 📋 Resumen Ejecutivo
Se investigó y documentó un incidente de Denegación de Servicio (DoS) dirigido contra la infraestructura de red interna de una organización multimedia. El ataque consistió en una inundación masiva de paquetes ICMP entrantes (*ICMP Flood*), lo que provocó una caída total en la disponibilidad de los servicios de red durante aproximadamente **2 horas**, impidiendo que el tráfico legítimo accediera a los recursos internos.

---

## 🔍 Análisis Técnico bajo el Marco NIST (CSF)

### 1. Identificar (Identify)
* **Vector de ataque:** Inundación de solicitudes *ping* (paquetes ICMP entrantes) desde el exterior hacia la red interna.
* **Causa raíz / Vulnerabilidad:** Cortafuegos (firewall) perimetral sin reglas configuradas para filtrar o limitar tráfico ICMP entrante.
* **Impacto operativo:** Saturación del ancho de banda y pérdida de disponibilidad de los servicios internos durante 2 horas.

### 2. Proteger (Protect)
Para erradicar la vulnerabilidad y endurecer el perímetro de red, se implementaron los siguientes controles preventivos:
* **Limitación de tasa (*Rate Limiting*):** Creación de una regla en el firewall para restringir el volumen máximo de paquetes ICMP entrantes permitidos por segundo.
* **Filtrado anti-spoofing:** Activación de verificación de dirección IP de origen en el firewall para descartar paquetes ICMP con direcciones falsificadas.
* **Prevención de intrusiones (IPS):** Despliegue de reglas para bloquear automáticamente paquetes ICMP que coincidan con patrones de ataque conocidos.

### 3. Detectar (Detect)
Para reducir el tiempo de detección ante futuros eventos anómalos:
* **Monitoreo continuo:** Implementación de software de supervisión de tráfico de red para establecer una línea base e identificar picos inusuales de paquetes.
* **Detección de intrusiones (IDS) y SIEM:** Integración de alertas tempranas y correlación de registros (*logs*) de red para notificar de inmediato al equipo de seguridad ante patrones sospechosos.

### 4. Responder (Respond)
* **Contención inmediata:** Bloqueo temporal de todo el tráfico ICMP entrante en el perímetro y aislamiento de servicios de red no críticos para liberar recursos.
* **Comunicación y documentación:** Notificación formal a la alta gerencia sobre el impacto del incidente, actualización del cuaderno de estrategias (*playbook*) de respuesta ante ataques DoS y capacitación al personal técnico.

### 5. Recuperar (Recover)
* **Restauración de servicios:** Una vez mitigada la inundación de paquetes y aseguradas las reglas del firewall, se restablecieron de forma escalonada los servicios de red críticos.
* **Verificación:** Comprobación de la estabilidad y el flujo normal de las comunicaciones internas para garantizar la continuidad operativa.

---

## 💡 Lecciones Aprendidas
Un firewall perimetral sin una línea base de endurecimiento (*hardening*) expone la disponibilidad de toda la red ante ataques volumétricos básicos. La combinación de reglas restrictivas en el firewall, monitoreo continuo de registros y un *playbook* actualizado permite contener incidentes de denegación de servicio en minutos en lugar de horas.
