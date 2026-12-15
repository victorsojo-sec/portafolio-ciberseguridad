# 🛡️ Análisis de Tráfico de Red: Detección de Tráfico HTTP sin Cifrar y Riesgo de Ataque *On-Path* (`tcpdump`)

## 📌 Contexto del Escenario (El Problema)
Durante una revisión de tráfico de red en un equipo cliente (`your.machine`), se analizó una captura de paquetes generada con `tcpdump` tras detectarse un volumen inusual de tráfico web saliente y redirecciones sospechosas hacia dominios externos.

---

## 🔍 Hallazgos Técnicos del Registro (`tcpdump`)

### 1. Protocolos y Puertos Involucrados
* **Protocolo principal:** `HTTP` (puerto `80`), protocolo de la capa de aplicación del modelo TCP/IP que transmite datos en texto plano (sin cifrar).
* **Protocolos de soporte:** `TCP` en la capa de transporte y `DNS` (puerto `53`) para la resolución de nombres de dominio.
* **Puertos observados:** Puerto `80` (servidor web HTTP), puerto `53` (servidor DNS `dns.google.domain`) y puertos efímeros del cliente `36086` y `56378`.

### 2. Reconstrucción Cronológica del Incidente

| Marca de Tiempo | Origen -> Destino | Protocolo / Puerto | Actividad Registrada |
| :--- | :--- | :---: | :--- |
| `14:18:32` | `your.machine:52444` -> `dns.google.domain` | DNS (`53`) | Consulta tipo `A` para `yummyrecipesforme.com` -> resuelve a **`203.0.113.22`**. |
| `14:18:36` | `your.machine:36086` -> `yummyrecipesforme.com` | TCP / HTTP (`80`) | Saludo TCP (`[S]`, `[S.]`, `[.]`) y petición `HTTP: GET / HTTP/1.1` seguida de alto volumen de tráfico sin cifrar. |
| `14:20:32` | `your.machine:52444` -> `dns.google.domain` | DNS (`53`) | Consulta tipo `A` para `greatrecipesforme.com` -> resuelve a **`192.0.2.17`**. |
| `14:25:29` | `your.machine:56378` -> `greatrecipesforme.com` | TCP / HTTP (`80`) | Nueva conexión TCP y petición `HTTP: GET / HTTP/1.1` generando tráfico HTTP adicional sin cifrar. |

### 3. Diagnóstico del Vector de Ataque
Al utilizar **HTTP (puerto 80)** en lugar de **HTTPS (puerto 443)**, toda la comunicación entre el cliente y el servidor viajó sin cifrado. Esta falta de confidencialidad e integridad expuso la sesión a un **ataque en ruta (*on-path* / Man-in-the-Middle)**, permitiendo que un actor malicioso interceptara el tráfico en texto plano o redirigiera al usuario hacia el dominio no autorizado `greatrecipesforme.com`.

---

## 🛡️ Medidas de Mitigación y Endurecimiento
Para proteger la comunicación en tránsito y defender los accesos web contra ataques de fuerza bruta e interceptación:

* **Cifrado obligatorio en tránsito:** Migrar el sitio web de `HTTP` (puerto `80`) a **`HTTPS` (puerto `443`)** mediante certificados TLS para cifrar credenciales y datos de sesión.
* **Autenticación Multifactor (MFA):** Exigir un segundo factor de verificación para impedir el acceso no autorizado incluso si una contraseña resulta comprometida o adivinada.
* **Políticas de contraseñas robustas:** Imponer longitud mínima, complejidad de caracteres, rotación periódica y prohibición de reutilización de claves.
* **Protección contra fuerza bruta automatizada:** Configurar bloqueo temporal de cuentas tras múltiples intentos fallidos de inicio de sesión e implementar desafíos **CAPTCHA** para frenar bots.

---

[← Volver al Portafolio Principal](./README.md)
