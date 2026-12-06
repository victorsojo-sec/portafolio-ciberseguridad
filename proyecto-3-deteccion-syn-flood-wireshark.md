### 3. Evidencia de Impacto en Usuarios Legítimos
* **Tráfico normal previo:** Clientes legítimos como `198.51.100.23` y `198.51.100.14` completaban el saludo de tres vías y recibían respuestas `HTTP/1.1 200 OK`.
* **Degradación del servicio:** Una vez saturada la cola del servidor por la inundación `SYN`, las peticiones de usuarios legítimos posteriores (`198.51.100.5`, `.16`, `.7`, `.22`, `.9`) fueron rechazadas mediante paquetes **`[RST, ACK]`** o fallaron con errores **`HTTP/1.1 504 Gateway Time-out`**.

### 📊 Muestra del Registro de Paquetes Capturados

| Estado | No. | Tiempo (s) | IP Origen | IP Destino | Protocolo | Información del Paquete |
| :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| 🟢 Normal | 47 | 3.144521 | `198.51.100.23` | `192.0.2.1` | TCP | `42584 -> 443 [SYN] Seq=0` |
| 🟢 Normal | 48 | 3.195755 | `192.0.2.1` | `198.51.100.23` | TCP | `443 -> 42584 [SYN, ACK] Seq=0` |
| 🟢 Normal | 49 | 3.246989 | `198.51.100.23` | `192.0.2.1` | TCP | `42584 -> 443 [ACK] Seq=1` |
| 🟢 Normal | 50 | 3.298223 | `198.51.100.23` | `192.0.2.1` | HTTP | `GET /sales.html HTTP/1.1` |
| 🟢 Normal | 51 | 3.349457 | `192.0.2.1` | `198.51.100.23` | HTTP | `HTTP/1.1 200 OK (text/html)` |
| 🔴 Ataque | 52 | 3.390692 | `203.0.113.0` | `192.0.2.1` | TCP | `54770 -> 443 [SYN] Seq=0` *(Inicio de ráfaga de 140 SYN)* |
| 🔴 Ataque | 57 | 3.664863 | `203.0.113.0` | `192.0.2.1` | TCP | `54770 -> 443 [SYN] Seq=0` |
| 🟡 Fallo | 73 | 6.230548 | `192.0.2.1` | `198.51.100.16` | TCP | `443 -> 32641 [RST, ACK] Seq=0` |
| 🟡 Fallo | 77 | 7.330577 | `192.0.2.1` | `198.51.100.5` | HTTP | `HTTP/1.1 504 Gateway Time-out` |

---

## 🛡️ Recomendaciones de Mitigación
# 🛡️ Análisis de Tráfico de Red: Detección de Ataque TCP SYN Flood en Wireshark

## 📌 Contexto del Escenario (El Problema)
Los usuarios de un sitio web comenzaron a experimentar errores de tiempo de espera agotado (*HTTP 504 Gateway Time-out*) al intentar cargar la página `/sales.html` en el servidor `192.0.2.1` (puerto `443`). Se analizó una captura de tráfico de red en Wireshark para identificar la causa de la interrupción.

---

## 🔍 Hallazgos del Análisis de Paquetes

### 1. Identificación del Ataque y Causa Raíz
* **Tipo de ataque:** Inundación TCP SYN (*SYN Flood* / Denegación de Servicio).
* **IP de origen maliciosa:** `203.0.113.0` (puerto origen `54770`).
* **Servidor afectado:** `192.0.2.1` (puerto destino `443`).
* **Evidencia en los registros:** A partir del segundo `3.39`, la IP `203.0.113.0` envió una ráfaga masiva de **140 paquetes `[SYN]`** repetitivos sin completar el saludo de tres vías.

### 2. Funcionamiento Técnico de la Interrupción
Para establecer una conexión normal mediante el protocolo TCP, el cliente y el servidor realizan un saludo de tres vías:
1. **SYN:** El cliente envía un paquete `SYN` al servidor para solicitar el inicio de la conexión y sincronizar los números de secuencia iniciales.
2. **SYN-ACK:** El servidor responde con un paquete `SYN-ACK` confirmando la recepción (`ACK`) y enviando su propio número de secuencia (`SYN`).
3. **ACK:** El cliente envía el paquete final `ACK` para confirmar la recepción, dejando la conexión establecida.

**Impacto del ataque:**
Al recibir cientos de solicitudes `SYN` desde `203.0.113.0` que nunca devuelven el paquete final `ACK`, el servidor mantiene abiertas múltiples conexiones incompletas (*semiabiertas*) en memoria hasta agotar su cola de conexiones disponibles.

### 3. Evidencia de Impacto en Usuarios Legítimos
* **Tráfico normal previo:** Clientes legítimos como `198.51.100.23` y `198.51.100.14` completaban el saludo de tres vías y recibían respuestas `HTTP/1.1 200 OK`.
* **Degradación del servicio:** Una vez saturada la cola del servidor por la inundación `SYN`, las peticiones de usuarios legítimos posteriores (`198.51.100.5`, `.16`, `.7`, `.22`, `.9`) fueron rechazadas mediante paquetes **`[RST, ACK]`** o fallaron con errores **`HTTP/1.1 504 Gateway Time-out`**.

---

## 🛡️ Recomendaciones de Mitigación
* **Activar SYN Cookies:** Permitir que el servidor gestione solicitudes `SYN` sin reservar recursos de memoria hasta que el cliente complete el tercer paso (`ACK`).
* **Limitación de tasa en el cortafuegos:** Configurar reglas en el firewall para bloquear o restringir direcciones IP que envíen un número excesivo de paquetes `SYN` por segundo.
* **Ajuste de tiempos de espera (*SYN Backlog*):** Reducir el tiempo que el servidor mantiene en espera una conexión semiabierta antes de descartarla.
