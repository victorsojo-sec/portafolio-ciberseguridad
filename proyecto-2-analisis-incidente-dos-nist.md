# 🛡️ Análisis de Incidente de Seguridad: Ataque DoS (Inundación ICMP) bajo el Marco NIST

## 📌 Contexto del Escenario (El Problema)
Una empresa multimedia que ofrece servicios de diseño web, diseño gráfico y soluciones de marketing digital sufrió un ataque de Denegación de Servicio (DoS) que comprometió la disponibilidad de su red interna durante **dos horas**.

Durante el incidente:
* Los servicios de red dejaron de responder repentinamente debido a una avalancha masiva de paquetes ICMP entrantes (*ICMP Flood*).
* El tráfico legítimo de la red interna quedó bloqueado y sin acceso a los recursos.
* La investigación posterior reveló que el atacante aprovechó un **cortafuegos (firewall) perimetral sin reglas configuradas** para inundar la red con solicitudes *ping* (ICMP).

---

## 📋 Resumen Ejecutivo de la Respuesta
El equipo de gestión de incidentes contuvo la emergencia bloqueando los paquetes ICMP entrantes, desconectando temporalmente los servicios no críticos y restableciendo la operatividad de los sistemas esenciales. Posteriormente, se aplicaron controles de endurecimiento y monitoreo para evitar la recurrencia del ataque.

---

## 🔍 Análisis Técnico bajo el Marco NIST (CSF)

### 1. Identificar
* **Vector de ataque:** Inundación de solicitudes *ping* (paquetes ICMP entrantes) desde el exterior hacia la red interna.
* **Causa raíz / Vulnerabilidad:** Cortafuegos (firewall) perimetral sin reglas de filtrado ni limitación de tráfico ICMP.
* **Impacto operativo:** Saturación del ancho de banda e indisponibilidad total de los servicios internos durante 2 horas.

### 2. Proteger
Para cerrar la vulnerabilidad y endurecer el perímetro de red, se implementaron los siguientes controles preventivos:
* **Limitación de tasa (*Rate Limiting*):** Regla en el cortafuegos para restringir el volumen máximo de paquetes ICMP entrantes por segundo.
* **Filtrado anti-spoofing:** Verificación de la dirección IP de origen en el cortafuegos para descartar paquetes ICMP con direcciones falsificadas.
* **Prevención de intrusiones (IPS):** Configuración de reglas para filtrar y bloquear automáticamente tráfico ICMP con firmas sospechosas.

### 3. Detectar
Para reducir el tiempo de detección ante futuros eventos anómalos:
* **Monitoreo continuo:** Despliegue de software de supervisión de red para identificar patrones de tráfico anómalos respecto a la línea base.
* **Detección de intrusiones (IDS) y SIEM:** Correlación de registros (*logs*) y alertas tempranas para notificar al equipo de seguridad ante picos inusuales de tráfico.

### 4. Responder
* **Contención inmediata:** Bloqueo del tráfico ICMP entrante en el perímetro y aislamiento temporal de servicios de red no críticos.
* **Gestión y documentación:** Notificación a la alta gerencia sobre el incidente, actualización del cuaderno de estrategias (*playbook*) de respuesta ante ataques DoS y capacitación al equipo técnico.

### 5. Recuperar
* **Restauración de servicios:** Restablecimiento escalonado de los servicios de red críticos una vez mitigado el ataque y aseguradas las reglas del cortafuegos.
* **Verificación:** Comprobación del flujo normal de comunicaciones internas para garantizar la continuidad operativa.

---

## 💡 Lecciones Aprendidas
Un cortafuegos perimetral sin una línea base de endurecimiento (*hardening*) expone la disponibilidad de toda la red ante ataques volumétricos básicos. Combinar reglas restrictivas de filtrado, monitoreo continuo de registros y un *playbook* actualizado permite contener incidentes de denegación de servicio en minutos.

---

[← Volver al Portafolio Principal](./README.md)
