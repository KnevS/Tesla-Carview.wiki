# Descripción de funcionalidades

🌐 **Language / Sprache**

| | |
|---|---|
| 🇬🇧 **[English](Features)** | English version |
| 🇩🇪 **[Deutsch](DE-Features)** | Deutsche Version |
| 🇫🇷 **[Français](FR-Features)** | Version française |
| 🇪🇸 **[Español](ES-Features)** | Estás aquí |
| 🇹🇷 **[Türkçe](TR-Features)** | Türkçe sürüm |
| 🇬🇷 **[Ελληνικά](EL-Features)** | Ελληνική έκδοση |

---

Tesla Carview cubre todo el ciclo de vida de tu Tesla — desde el seguimiento de cada viaje hasta el control del vehículo, la planificación de rutas y la gestión de los costes de carga. Todo funciona en tu propio servidor.

---

## ¿Qué ofrece Tesla Carview?

| Módulo | Resumen |
|---|---|
| 📊 Panel | Estado en vivo, estadísticas, widget de tarifa, salud del sistema |
| 🚗 Diario de viajes | Viajes registrados automáticamente, exportación PDF conforme |
| ⚡ Carga | Sesiones, ubicaciones, sincronización Monta, facturas de costes |
| 🔋 Batería | Salud, degradación, historial de autonomía |
| 🗺️ Planificador | Enrutamiento OSRM, mapa de cargadores, enviar al Tesla |
| 🎮 Control | Clima, cerraduras, carga, OTA, carga programada |
| 📝 Libro de mantenimiento | Registros, intervalos, recordatorios push |
| 💬 Grok Chat | Asistente IA xAI con contexto del vehículo |
| 📤 Exportar | CSV, JSON, facturas PDF, copia de seguridad completa |
| 🔐 Seguridad | Passkeys, MFA (TOTP), QR-SSO para el navegador Tesla |
| 🌍 Multilingüe | DE · EN · FR · ES · TR · EL |
| 📱 PWA | Instalable en la pantalla de inicio, shell sin conexión |
| 📈 Análisis | Tabla de métricas de viaje, mapa de calor geográfico (4 capas, colores propios), análisis de zonas del viaje |

---

## 📊 Panel

El panel es tu vista central:
- **Estado en vivo** — nivel de batería, autonomía, ubicación, estado de carga
- **Últimos viajes** — los 5 últimos con distancia y consumo
- **Estadísticas mensuales** — kilómetros, energía, costes de carga
- **Widget de tarifa dinámica** — precio actual (aWATTar DE/AT, Tibber) con gráfico de 24 h y ventana de carga automática
- **Intervalos de mantenimiento** — recordatorios de ITV, aceite, líquido de frenos, etc.
- **Perspectivas semanales «Tu semana» (v3.30)** — tarjeta con indicaciones claras: kilometraje, consumo frente al promedio de 90 días (incl. motivo por frío), coste de carga y anomalías abiertas. Pura estadística, opcional refinada con LLM local.
- **Salud del sistema** — estado de la API Tesla, Fleet Telemetry, tamaño de la base de datos

El panel es totalmente personalizable en **Configuración → Iniciar asistente**.

---

## 🚗 Viajes (Diario de viajes)

Cada viaje se registra automáticamente:
- Lugar de inicio y fin (dirección + coordenadas GPS)
- Distancia, duración, velocidad media
- Consumo de energía (kWh y kWh/100 km)
- Nivel de batería al inicio/fin
- Clasificación del viaje (privado / trabajo / negocio)


### Filtro de periodo y selección (v3.54.0 / v3.56.0)
Sobre la lista de viajes, una **barra de periodo** ofrece selección rápida (7 días, 30 días, este mes, mes pasado, este año) o límites libres desde/hasta. Al lado está el total del periodo: **kilómetros, energía consumida (kWh) y número de viajes** — calculado en el servidor sobre todos los viajes del periodo, no solo sobre la página cargada. Si algunos viajes no tienen valor de energía (viajes solo con GPS), la cifra en kWh lleva un `*` e indica de cuántos viajes procede.

El modo **Seleccionar** añade una casilla por viaje y «todos los cargados», y suma los viajes marcados en la parte inferior: número, distancia, energía, consumo medio y tiempo de conducción.

El consumo medio se calcula ponderado (energía total ÷ distancia total), así que un trayecto de 400 m no puede distorsionarlo.

### Diario conforme BMF
- Campos de socio comercial y propósito del viaje
- Numeración secuencial y función de bloqueo
- **Exportación PDF** en A4 horizontal con todos los campos obligatorios
- Fusión y división de viajes, creación manual

---

### Impuesto coche de empresa (v3.45.0)
Compara la regla del 1 % con el método del libro de ruta y calcula el beneficio en especie — con **tasa para VE dependiente de la fecha** (0,25/0,5 %, límite de precio de catálogo según la fecha de compra). Solo vehículos totalmente eléctricos (BEV), solo coches de empresa, en alemán.

### Libro de ruta a prueba de manipulaciones (v3.47.0)
Cada cambio de un viaje va a una **cadena hash enlazada y firmada con HMAC** — el historial no puede alterarse sin dejar rastro (GoBD). Verificación de integridad + declaración en el PDF fiscal.

## 📈 Métricas de viaje, mapa de calor y análisis de zonas

- **Métricas de viaje (v3.37)** — tabla ordenable de todos los viajes: duración, distancia, consumo, velocidad y potencia como mín/máx/media; tarjetas de resumen, exportación CSV, alcance hasta «Todas»
- **Mapa de calor geográfico (v3.38–v3.41)** — mapa con cuatro capas activables por separado: viajes (densidad inicio/fin), cargas, lugares de carga y trayectos (como líneas); periodo seleccionable, color de cada capa ajustable
- **Análisis de zonas del viaje (v3.39)** — rangos de velocidad, zonas propias (geocercas/lugares de carga) o un tramo libre: valores en tabla + resaltado en el mapa, marcadores de Vmax, potencia máxima, regeneración y paradas
- **App Hub: apps propias (v3.40)** — los admins crean sus propias web apps (emoji, nombre, URL, nota), categoría «Propias», registro de auditoría

---

## ⚡ Carga

Todas las sesiones de carga se registran automáticamente:
- Ubicación, energía añadida (kWh), coste estimado, velocidad y duración
- Indicador de carga en casa (🏠) via integración Monta

### Historial por sesión, coste por lugar y mejores franjas (v3.24–v3.26)
- **📈 Ver progreso** — cada sesión muestra su curva de potencia/estado de carga y las cifras clave, más una estimación del consumo de red.
- **Coste por lugar** — agrega por ubicación (cargas, kWh, coste total, precio medio €/kWh).
- **Mejores franjas de carga** — con un proveedor de precios conectado (aWattar/Tibber en Ajustes → Tarifa), muestra el precio actual y la mejor franja de 4 h/8 h de las próximas 24 h.

Todo es estadística pura y local.

Define tus puntos habituales en **Configuración → Ubicaciones de carga**.

**Integración Monta** disponible para **todos los vehículos** — configurar por vehículo en **Configuración → Perfil del vehículo → Carga en casa**:
- Vehículos privados: sesiones Monta como carga en casa (badge 🏠, detección automática).
- Coches de empresa: además, facturación completa — resumen mensual, PDF de reembolso, plantilla para el empleador.

Genera facturas PDF para reembolso (**Facturación → Crear factura**) — completamente del lado del cliente. Las funciones de facturación son exclusivas para **coches de empresa**.

---

### Validación OwnTracks (v3.11.0)
Si usas OwnTracks para GPS, tres líneas de defensa protegen tus datos:
- **Validación Bluetooth** — un atajo de iOS informa «en el Tesla» / «fuera», los trayectos fuera son ignorados
- **Bloqueo de trayecto** — solo un dispositivo activo por Tesla, evita duplicados
- **Pausa manual** — freno de emergencia para vacaciones con coche alquilado, etc.

Configuración paso a paso en el manual bajo `{#owntracks-validation}`.

### Planificador de carga (v3.42.0)
El **planificador de carga** (navegación **Planificación → Planificador de carga**) elige de la tarifa dinámica (aWATTar/Tibber) las **horas más baratas antes de la salida**, no necesariamente consecutivas. Introduce la carga actual/objetivo, la capacidad de la batería, la potencia de carga y la hora de salida; devuelve la energía a cargar, el tiempo de carga, el coste óptimo y el ahorro frente a cargar de inmediato, además de un gráfico de barras con las horas de carga resaltadas en verde. Solo análisis de la curva de precios: sin acceso al vehículo, funciona sin la Fleet API.

### Reembolso profesional/privado (v3.43.0)
Para coches de empresa, la facturación divide el coste de carga en casa entre profesional/privado y genera un PDF de reembolso — por **tarifa plana** (§ 3 Nr. 50 EStG alemán, 30/70 €/mes) o **cuota por km** (parte profesional × coste de carga en casa). Solo coches de empresa, en alemán.

### Carga con excedente solar (v3.44.0)
Carga solo con excedente solar: lee el excedente de un **sensor de Home Assistant** (API REST local) y deriva la corriente de carga recomendada (`excedente ÷ (tensión × fases)`). «Aplicar ahora» fija la corriente e inicia/detiene la carga (Fleet API + clave virtual). Totalmente local, sin nube.

---

## 🔋 Batería — Panel de salud (Companion)

### Salud y pronóstico (v3.27) + tendencia de descarga en reposo (v3.28)
Proyección lineal de la autonomía normalizada al 100 % con banda de confianza (degradación anual, autonomía en 3 años, tiempo hasta el 80 %), más un aviso cuando el consumo en reposo muestra una tendencia al alza sostenida. Estadística pura, sin IA.

Seis secciones en `/battery`, **totalmente local y solo estadística** (sin IA, sin nube salvo una única consulta meteo para preacondicionamiento):

**Fase 1 (desde v3.6.0):**
- Historial de autonomía (rated_range máx. móvil)
- Degradación (primera vs. última medición, codificada por color)
- Curva de carga (agregado por banda de SOC + dispersión kW vs. SOC inicial)
- Eficiencia vs. temperatura exterior (kWh/100 km en intervalos de 5 °C)
- Descarga fantasma (pérdida de SOC/h en parado, filtrada alrededor de trayectos/cargas)
- Anomalías (en vivo: saltos SOC/autonomía, eficiencia atípica)

**Fase 2 (desde v3.7.0):**
- **Alertas Companion** — anomalías persistentes con notificación push única y acciones «Marcar como vista / Descartar»
- **Sugerencia de preacondicionamiento** — push cuando se espera temperatura <5 °C o >30 °C a su hora habitual de salida, aprendida de los últimos 30 días

Fuentes: `battery_snapshots`, `trips`, `charging_sessions`, más una llamada Open-Meteo única para preacondicionamiento. Persistencia en `battery_anomalies` y `precondition_suggestions` con restricciones UNIQUE (idempotente). El motor Companion se ejecuta cada noche + cada 6 horas.

---

### Certificado SoH (v3.46.0)
Certificado de salud de la batería en PDF para devolución de leasing/reventa — autonomía al 100 %, tasa de degradación, previsión hasta el 80 %, opcional SoH en %. Estimación estadística, sin garantía.

### Detective del sueño (v3.58.0)
En el monitor de sueño: «¿Por qué no duerme mi coche?». Con Fleet Telemetry (Tesla solo envía datos mientras el coche está despierto) se ve cuánto tiempo estuvo despierto el coche aparcado y cuánto cuesta en carga y dinero. Además, un desglose diario e indicios basados en datos sobre la causa: consumo aparcado (modo Centinela, climatización), fases de sueño que terminan en minutos, despertares regulares. Requiere Fleet Telemetry activa.

### Invierno (v3.59.0)
Lo que el frío le cuesta a tu coche: consumo según temperatura en tramos de 5 °C frente a tu referencia a 15–25 °C, recargo por frío en cada trayecto (también en el detalle), autonomía con helada para 7 días y consejos de invierno. Las temperaturas exteriores que faltan se completan con Open-Meteo enviando solo coordenadas redondeadas a ~11 km. El recordatorio de preacondicionar con el cable conectado funciona de nuevo desde la v3.59.0.

### Resumen del año (v3.60.0)
Tu año al volante en cifras: kilómetros, trayectos, CO₂ ahorrado, carga (energía, parte en casa, coste), kilómetros por mes y lo más destacado como el trayecto más largo y el más frío. La tarjeta del año se puede guardar o compartir como imagen (1080 × 1350); solo contiene cifras, ningún lugar.

### Novedades en la app (v3.61.0)
Lo que trae cada actualización aparece como aviso informativo arriba en la app (con salto directo a la función), como punto en el icono de megáfono y en la página «Novedades» (`/news`). Las entradas pertenecen a la versión instalada, sin consultar servidores ajenos; la web muestra las mismas entradas.

## 🗺️ Planificador de ruta

**Autonomía personal en lugar del WLTP (v3.29):** el estado de carga a la llegada se calcula a partir de tu consumo real dependiente de la temperatura, con banda de confianza y aviso «podría quedar justo». Estadística pura.

Planifica rutas con antelación y envíalas directamente a la navegación del Tesla:
- **Punto de inicio** — desde el GPS del vehículo, del navegador o entrada manual
- **Búsqueda de destino** — geocodificación Nominatim via proxy backend
- **Hasta 5 paradas** intermedias
- **Enrutamiento OSRM** — motor open-source, sin cuenta necesaria
- **SoC estimado de llegada** — basado en tu consumo real
- **Superposición de cargadores** — estaciones de carga rápida (CCS, CHAdeMO, Tesla) via OpenChargeMap
- **Filtro por operador** — cuando se encuentran varios operadores, una barra de filtros permite limitarse a uno; afecta tanto al mapa como al cálculo automático del plan de carga
- **Comentarios de la comunidad** — al hacer clic en una estación se cargan hasta tres comentarios recientes de usuarios de OpenChargeMap (autor, fecha, texto)
- **Enviar al Tesla** — un toque envía el destino a la navegación del vehículo
- **Guardar rutas** — rutas favoritas para acceso rápido
- **Alternativa ABRP** — enlace opcional a A Better Route Planner
- **Pronóstico de kWh y tiempo total** — cada parada de carga muestra la energía estimada añadida en kWh además del tiempo, con un total para toda la ruta; con un plan de carga activo se muestra también el tiempo total del viaje (conducción + carga + pausas) y un desglose por tramos
- **Planificar pausas** — añade una o varias pausas con etiqueta y duración opcionales; se incorporan a la hora de llegada/salida calculada y a la exportación ICS. Solo para la sesión actual, no se guardan con las rutas guardadas

---

## 🎮 Control del vehículo

- 🌡️ Climatización, temperatura, asientos/volante calefactados, modos Camp/Dog/Keep
- 🔓 Cerraduras, 💡 Luces, 🚪 Maletero/frunk, 🪟 Ventanas
- 🔌 Carga (tapa, amperaje, inicio/parada)
- ⏰ Carga programada, 🔄 Actualizaciones OTA, 🎵 Boombox

---

## 📝 Libro de mantenimiento

Documenta todos los eventos de mantenimiento: fecha, categoría, coste, kilometraje, taller.

Configura intervalos recurrentes en **Configuración → Intervalos de mantenimiento**. Se envían notificaciones push 30 días y 1 000 km antes de cada vencimiento.

**Mantenimiento predictivo y perspectiva de costes (v3.31):** para los intervalos en km, TeslaView proyecta según tu kilometraje cuándo vencerá cada tarea; el panel TCO muestra además una previsión de costes a 12 meses. Estadística pura.

---

## 💬 Grok Chat (Asistente IA)

Haz preguntas sobre tus datos Tesla en lenguaje natural, impulsado por xAI Grok:
- Contexto de viajes, sesiones de carga y datos del vehículo
- Respuestas en streaming, historial guardado, presupuesto diario configurable
- Las solicitudes van por el backend — nunca directamente a xAI

> Requiere `XAI_API_KEY` en `.env`. Obtén una clave en [console.x.ai](https://console.x.ai).

---

## 🔐 Seguridad & Autenticación

### Passkeys (WebAuthn)
Inicia sesión con Face ID, Touch ID o una llave de hardware.

### MFA (TOTP)
Autenticación de dos factores con cualquier aplicación autenticadora.

### QR-SSO para el navegador Tesla
1. El navegador Tesla muestra un código QR (válido 5 min)
2. Escanea con tu teléfono
3. Autentícate con el passkey/Face ID de tu teléfono
4. La sesión del navegador Tesla se desbloquea automáticamente

---

## 🧙 Asistente de configuración

Relanzable desde **Configuración → Iniciar asistente**.

**Pasos de administrador (primera configuración):** idioma → Tesla OAuth → vehículos → Virtual Key → Fleet Telemetry → precio electricidad → contenido legal → APIs externas → monitorización (SMTP + Anthropic) → diseño → color → unidades → panel → navegación → notificaciones → resumen

Los usuarios no administradores solo ven los pasos de diseño, unidades, panel, navegación, notificaciones y resumen.

---

## 🌡️ Tarifa dinámica (aWATTar / Tibber)

- Precio actual y gráfico de 24 h en el panel
- **Ventana de carga automática** — una pulsación programa la carga en la ventana de 4 h más barata

---

## 📱 PWA

Instala Tesla Carview en tu pantalla de inicio:
- **Android/Chrome escritorio:** icono de instalación en la barra de direcciones
- **iOS Safari:** Compartir → "Añadir a pantalla de inicio"
- **Navegador Tesla:** Menú → "Añadir a pantalla de inicio"

---

## 📤 Exportar & Copia de seguridad

- Viajes, sesiones de carga, libro de mantenimiento — CSV o JSON
- **Copia de seguridad completa** — JSON restaurable via **Admin → Gestión de datos**

---

## 📅 ICS Calendar Export

Planned routes can be exported as `.ics` files and imported into any calendar application. `CLASS:PRIVATE` is set automatically. Available in the Route Planner after a route has been calculated.

---

## 🛞 Tire Pressure (TireMap)

Top-down car silhouette with color-coded tires: green (OK), yellow (outside recommendation), red (critical). Tooltip and legend included.

---

## ♻️ Recuperation Statistics

Trip detail: recovered kWh, recuperation share (%), net consumption after recuperation. Only shown when data is available.

---

## 🔲 Control Layout Toggle

Switch between tile layout and compact list view in Vehicle Control. Preference saved in `localStorage`.

---

## 🛡️ Autodiagnóstico operativo (v3.32)

Bajo demanda y cada semana, TeslaView verifica la seguridad y la integridad de las copias (cobertura MFA, clave de cifrado, integridad SQLite, vigencia e integridad de la última copia) como informe tipo semáforo. Diagnóstico puro, sin IA.

---

## 🛞 Tendencia de presión de neumáticos (v3.33)

Registra la presión por neumático como serie temporal y detecta pérdidas lentas **compensadas por temperatura** (sin falsas alarmas por frío). Avisa por push/Telegram/email; TireMap muestra un anillo de aviso, una insignia y la tendencia. Pura estadística, local.

---

## 🍃 Puntuación de conducción (v3.34)

Tarjeta del panel que evalúa los últimos 30 días como índice de eficiencia relativo frente a tu propia media (0–100, banda tipo semáforo), más consejos basados en datos (frío, velocidad media, proporción de trayectos cortos). Pura estadística, local.

---

## 🔌 Curva de carga en vivo (v3.35)

Muestra la sesión de carga en curso en tiempo real (potencia, estado de carga) junto con la curva esperada de una sesión comparable, de modo que una limitación es visible al instante. Sin llamada extra a la API de Tesla.

---

## 💬 ¿Por qué Telegram y no WhatsApp / Signal?

TeslaView usa **Telegram + Web Push** como canales de notificación — gratis, conformes a ToS, sin cuenta de terceros.

**No implementado y por qué:**
- **WhatsApp**: solo via Meta Cloud API (cuenta Business + número pro verificado + aprobación de plantillas). Uso privado no previsto; las librerías no oficiales son violación de ToS con riesgo de baneo.
- **Signal**: sin API oficial para bots; forks auto-hospedados (signald) son frágiles.
- **Threema**: API oficial existe, pero de pago (~50 €/año).

Para usuarios decididos a usar WhatsApp: *whatsapp-web.js* puede añadirse uno mismo. No lo recomendamos.
