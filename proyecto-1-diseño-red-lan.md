# 🛡️ Proyecto 1: Diseño y Segmentación Segura de una Red de Área Local (LAN)

## 📋 Descripción del Escenario
Diseño de una arquitectura de red de área local (LAN) orientada a proteger los activos internos de una organización frente a amenazas externas e internas, aplicando principios de **defensa en profundidad** y **segmentación de red** (práctica desarrollada en el Certificado Profesional de Ciberseguridad de Google).

## 🗺️ Topología de Red Implementada

![Topología de Red LAN](Topologia-red-lan.PNG)

## 🔒 Controles y Arquitectura de Seguridad Aplicados

1. **Defensa en Profundidad (Doble Capa de Firewall):**
   * **Firewall Perimetral:** Ubicado entre Internet y el Router principal para filtrar el tráfico entrante/saliente no autorizado antes de que alcance la infraestructura interna.
   * **Firewall Interno:** Situado entre el Router y el Switch para inspeccionar y restringir el tráfico que ingresa hacia los equipos de los usuarios finales.
2. **Aislamiento de Servicios Críticos:**
   * El **Servidor** está conectado directamente al Router en una zona intermedia entre ambos firewalls, permitiendo gestionar las peticiones de red sin exponer directamente los dispositivos internos en caso de compromiso.
3. **Segmentación por Tipo de Acceso:**
   * **Red Cableada (Switch):** Conecta las estaciones de trabajo principales mediante enlaces físicos controlados.
   * **Red Inalámbrica (Wireless Access Point):** Aislada del núcleo cableado para gestionar los dispositivos móviles o portátiles con políticas de cifrado dedicadas (WPA2/WPA3).

## 💡 Recomendaciones Adicionales de Endurecimiento (Hardening)
* Configurar listas de control de acceso (ACL) estrictas en ambos firewalls bajo el **principio de menor privilegio**, cerrando todos los puertos innecesarios.
* Implementar **VLANs** en el Switch para separar el tráfico administrativo del tráfico de usuarios e invitados.
* Habilitar cifrado **WPA3** y autenticación robusta en el punto de acceso inalámbrico.

---

[← Volver al Portafolio Principal](./README.md)
