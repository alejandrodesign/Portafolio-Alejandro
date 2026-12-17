# 👋 Hola, soy Alejandro segovia 

> Desarrollador de software especializado en arquitecturas backend robustas, sistemas distribuidos y aplicaciones full-stack modernas. Estos repositorios demuestran implementaciones de producción real — no ejercicios académicos.

---

## 🚀 Portafolio de Proyectos

### 📦 Sobre los archivos `.zip`
Cada repositorio fue construido como un proyecto independiente y completo. Los archivos `.zip` contienen el código fuente íntegro, listo para instalar y ejecutar con un solo comando. Cada uno incluye tests automatizados, CI/CD con GitHub Actions, documentación técnica y configuración de seguridad lista para producción.

---

## 📁 . Zip 1 — `digital-maturity-roi-engine` · **MaturityPulse**

> Motor de Diagnóstico de Madurez Digital y Cálculo de ROI para Transformación Empresarial

**Stack:** Python 3.11+ · Zero dependencias de producción (stdlib puro) · pytest · ruff · bandit

### ¿Qué hace este proyecto?

- **Diagnóstico empresarial automatizado** — Lee un archivo `JSON` con los datos de una empresa y evalúa su nivel de madurez digital en 5 dimensiones: Procesos, Datos, Tecnología, Automatización y Cultura Digital. Cada dimensión tiene sub-indicadores ponderados que producen un score de 1.0 a 5.0.

- **Scoring multi-dimensional con pesos configurables** — Calcula el promedio ponderado de cada indicador dentro de cada dimensión. Los pesos son configurables por sector, no hardcodeados. Clasifica cada dimensión en 4 niveles: Inicial (1.0–2.0), Básico (2.1–3.0), Intermedio (3.1–4.0), Avanzado (4.1–5.0).

- **Benchmarking sectorial** — Compara los scores de la empresa analizada contra datos de referencia por sector (retail, manufactura, servicios, etc.), indicando si la empresa está por encima o por debajo del promedio del mercado en cada dimensión.

- **Cálculo de ROI por iniciativa** — Para cada iniciativa de digitalización, calcula: ahorro mensual (horas manuales reducidas × costo/hora + errores reducidos × costo/error), ROI a 12 meses, plazo de recuperación de inversión en meses, y VPN a 3 años con descuento del 10% anual.

- **Análisis de sensibilidad financiera** — Calcula el ROI en tres escenarios por cada iniciativa: pesimista (50% de la reducción esperada), base (100%) y optimista (120%). Permite tomar decisiones financieras bajo incertidumbre.

- **Priorización automática de roadmap** — Ordena las iniciativas en 3 fases según complejidad y ahorro: Quick Wins (0–3 meses, alto ahorro + baja complejidad), Proyectos Estratégicos (3–6 meses) y Transformación Estructural (6–12 meses).

- **Generación de 4 reportes en formatos distintos** — Al finalizar el análisis, produce automáticamente: `executive_report.md` (narrativa para el CEO), `initiatives_table.csv` (tabla financiera para el CFO), `roadmap_visual.txt` (diagrama ASCII para el COO), y `full_diagnostic.json` (todos los datos serializados para auditoría).

- **CLI con argparse** — Interfaz de línea de comandos que acepta argumentos: archivo de entrada, carpeta de salida, sector de benchmarking, y modo interactivo. Si se ejecuta sin argumentos, muestra un menú interactivo.

- **9 capas de seguridad** — Validación de path traversal con `.resolve()` + `is_relative_to()`, inputs sanitizados, money como `decimal.Decimal` (nunca float), dependencias de desarrollo con hashes verificados mediante `pip-audit`, análisis estático con `bandit`.

- **35 escenarios de test** — Cubre validación de inputs, scoring por dimensión, cálculo de ROI, generación de roadmap, generación de reportes, seguridad de paths, y tests de integración end-to-end. Coverage ≥90%.

---

## 📁 . Zip 2 — `payment-ledger-idempotent-api` · **LedgerForge**

> API de Pagos con Libro Mayor de Doble Partida e Idempotencia — Arquitectura Financiera de Nivel Producción

**Stack:** Python 3.11+ · FastAPI 0.115 · Pydantic v2 · SQLite WAL mode · slowapi · pytest-asyncio

### ¿Qué hace este proyecto?

- **Libro mayor de doble partida inmutable** — Cada transacción financiera genera exactamente un asiento de débito y un asiento de crédito en la tabla `ledger_entries`, ambos en una sola transacción atómica de base de datos. Los asientos son append-only: nunca se modifican ni eliminan. El saldo de cada cuenta se deriva en tiempo real mediante `SUM(CREDIT) - SUM(DEBIT)`, nunca se almacena directamente.

- **Idempotencia total de doble capa** — El sistema implementa dos capas de idempotencia: (1) el cliente envía una `Idempotency-Key` única con cada request; (2) el servidor guarda esa clave atómicamente junto con el asiento contable en la misma transacción `BEGIN IMMEDIATE`. Si la misma clave llega de nuevo — incluso concurrentemente — el servidor devuelve exactamente la misma respuesta original sin ejecutar nada nuevo.

- **Máquina de estados de transacciones forzada en DB** — Las transacciones siguen el flujo `PENDING → AUTHORIZED → POSTED → REVERSED → FAILED`. Un trigger de base de datos rechaza cualquier transición inválida incluso si el application code es bypasseado. No se puede reembolsar algo que no fue capturado; no se puede capturar algo ya reembolsado.

- **Reversiones contables puras** — Las reversiones no borran asientos existentes sino que crean asientos inversos (DEBIT se convierte en CREDIT y viceversa). Un constraint `UNIQUE` en `reversal_of` garantiza que cada transacción solo puede tener una reversión. Las reversiones son idempotentes: reintentar una reversión ya realizada devuelve la respuesta original.

- **Soporte multi-moneda con cuentas del sistema** — El sistema mantiene cuentas de tesorería separadas por moneda (PEN, USD, EUR) con UUIDs fijos. Los balances de cada moneda nunca se mezclan. Las cuentas del sistema pueden tener saldo negativo (equity), las cuentas de usuario no.

- **Patrón Outbox para notificaciones** — Cada cambio de estado de transacción escribe un evento en la tabla `outbox_events` dentro de la misma transacción atómica. Esto simula cómo sistemas reales notifican a terceros (bancos, webhooks) sin acoplar la escritura del libro mayor a llamadas HTTP externas.

- **Reconciliación matemática** — Endpoint de reconciliación que verifica que `SUM(todos los DEBIT) == SUM(todos los CREDIT)` en toda la base de datos. Esta invariante matemática, si se rompe, indica un bug crítico de integridad financiera.

- **11 capas de seguridad** — Docs deshabilitados en producción, rate limiting con slowapi, validación estricta con Pydantic v2, SQL con placeholders `?` (nunca f-strings), headers de seguridad, sanitización de inputs, WAL mode para concurrencia, `BEGIN IMMEDIATE` para serializar escrituras financieras.

- **40 escenarios de test** — Incluye: 10 reinicios concurrentes de la misma idempotency-key, transferencia con saldo exactamente insuficiente, reversión de una reversión (debe fallar), reconciliación después de 50 transacciones + 15 reversiones, transferencia entre cuentas de diferentes monedas (debe rechazarse), race condition con saldo compartido.

- **Demo en 11 pasos con ANSI colors** — Script `demo_scenario.py` que ejecuta un flujo completo en consola con output colorido, demostrando cada feature del sistema de principio a fin.

---

## 📁 . Zip 3 — `retail-pos-offline-sync` · **SyncVault**

> Sistema POS Retail con Sincronización Offline-First y Resolución de Conflictos Distribuida

**Stack:** Node.js 22 LTS · Express 5 · better-sqlite3 · BullMQ · Redis · Vitest · ES Modules

### ¿Qué hace este proyecto?

- **Arquitectura offline-first completa** — Cada terminal POS puede operar sin conexión a internet indefinidamente. Las ventas, devoluciones, ajustes de stock y cambios de precio se registran localmente con un UUID generado en el cliente (no en el servidor). Al reconectar, la cola de eventos se sincroniza automáticamente con el servidor central.

- **Control de versión optimista en inventario** — Cada fila de inventario tiene un campo `version` (entero). Cuando una terminal sincroniza, envía su `base_version`. El servidor aplica el cambio solo si la versión coincide (`UPDATE ... WHERE sku = ? AND version = ?`). Si otro proceso actualizó antes, se detecta automáticamente como conflicto sin usar locks pesimistas.

- **Reglas de conflicto específicas del dominio retail** — Los conflictos no se resuelven genéricamente sino con reglas de negocio explícitas: Precios → Last-Write-Wins (el precio con timestamp más reciente gana); Inventario → delta-sum (si dos terminales vendieron 3 unidades cada una mientras estaban offline, el central descuenta 6, no 3); Ventas → append-only (una venta offline siempre se registra aunque el stock sea negativo, se marca como CONFLICT pero no se elimina).

- **Cola de sincronización con BullMQ + Redis** — Los eventos de sincronización se procesan a través de una cola persistente respaldada por Redis con deduplicación a nivel de jobId (el `event_id` del cliente es el jobId de BullMQ, garantizando procesamiento exactamente-una-vez). Si Redis no está disponible, el sistema procesa los eventos directamente con degradación elegante.

- **Deduplicación de doble nivel** — Nivel 1: BullMQ usa el `event_id` del cliente como jobId (dedup a nivel de cola). Nivel 2: `INSERT ON CONFLICT(event_id)` en la tabla `sync_events` (dedup a nivel de base de datos). Una terminal que reintenta una sincronización después de un timeout no puede crear duplicados en ninguna capa.

- **Gestión de conflictos con resolución manual** — Los eventos conflictivos van a una cola especial accesible por supervisores. Cada conflicto puede ser: aprobado (aplica el delta de todas formas, permitiendo stock negativo temporal), rechazado (anula el evento), o escalado. Las aprobaciones y rechazos también son idempotentes.

- **Reconciliación de inventario** — Endpoint `/api/v1/reconcile` que verifica para cada SKU que `cantidad_inicial + suma_de_deltas_aplicados === cantidad_actual`. Si la ecuación no cierra, detecta una discrepancia de inventario que el sistema de conflictos no atrapó.

- **Dashboard de salud por terminal** — Cada terminal expone un endpoint de health con contadores de las últimas 24 horas: eventos pendientes, eventos aplicados, conflictos generados. Permite monitorear el estado de sincronización de cada sucursal en tiempo real.

- **12 capas de seguridad** — Helmet 8 con CSP estricto (`default-src 'none'`), autenticación por API key con SHA-256 hashing, rate limiting diferenciado (60 reads/min, 20 writes/min), express-validator 7 con allowlisting, SQL parametrizado, manejador de errores centralizado (mensajes genéricos al cliente, detalles en logs internos), body size limit 100kb, `dotfiles: "deny"`.

- **45 tests automatizados** — Cobertura de productos, inventario, sincronización (12 tests incluyendo conflictos), resolución de conflictos, terminales, seguridad (8 tests), concurrencia y simulación end-to-end. Coverage ≥90%.

- **Simulador de 5 tiendas con 7 fases** — Script `simulate_stores.js` que simula el ciclo completo: Setup → Operaciones online → Desconexión → Ventas offline con conflicto de stock → Reconexión + sincronización en batch → Resolución de conflictos → Reporte final con reconciliación. Output con colores ANSI, tablas ASCII y barras de progreso.

---

## 📁 . Zip 4 — `rental-ops-claude-react-supabase` · **NestBoard**

> Plataforma de Gestión Operativa de Alquileres con React 19, Supabase y Cloudflare Pages

**Stack:** React 19 · TypeScript strict · Vite 8 · TanStack Query 5 · Tailwind CSS 4 · Zod 4 · Supabase · Cloudflare Pages

### ¿Qué hace este proyecto?

- **Gestión completa de propiedades en alquiler** — CRUD de propiedades con campos extendidos: nombre, dirección, coordenadas GPS, tipo (apartamento/casa/local/bodega), renta mensual en centavos (nunca float), moneda (PEN/USD/EUR), estado, galería de fotos, y descripción. Vista dual que el usuario puede alternar entre grid de cards y tabla de datos. Mapa interactivo con Leaflet mostrando ubicaciones geográficas con markers coloreados según el estado de cada propiedad.

- **Sistema de reservas con validación anti-solapamiento a nivel de PostgreSQL** — Al crear una reserva, una exclusion constraint (`EXCLUDE USING gist`) en la base de datos impide matemáticamente que dos reservas con status `confirmed` o `active` se solaparen para la misma propiedad. Dos usuarios que reservan las mismas fechas simultáneamente: PostgreSQL rechaza la segunda de forma atómica. No depende del frontend ni del application code para prevenir el conflicto.

- **Calendario visual de disponibilidad** — Al seleccionar una propiedad para reservar, el componente muestra un calendario mensual donde las fechas bloqueadas tienen un pattern diagonal SVG (no simplemente un color plano), las disponibles brillan al hover, y el rango seleccionado se resalta en violeta. El componente `AvailabilityChecker` consulta disponibilidad en tiempo real mientras el usuario selecciona fechas, antes del submit.

- **Máquinas de estado forzadas por triggers de DB** — Las reservas siguen `pending → confirmed → active → completed → cancelled`. Las incidencias siguen `open → in_progress → resolved → closed`. Un trigger PL/pgSQL en PostgreSQL rechaza cualquier transición inválida incluso si se hace un UPDATE directo en la base de datos bypasseando la aplicación.

- **Gestión de incidencias de mantenimiento** — Creación de tickets con hasta 5 fotos subidas a Supabase Storage (validadas por MIME type y tamaño máximo 5MB), sistema de prioridades visual (LOW/MEDIUM/HIGH/CRITICAL con animación `pulse` en el borde para incidencias críticas), asignación a técnicos, timeline de actividad cronológico, notas de resolución, y auto-registro del timestamp de resolución via trigger.

- **Dashboard de KPIs en tiempo real** — Calculado por una Supabase Edge Function (Deno) que usa `service_role` para acceso privilegiado: total de propiedades por estado, tasa de ocupación, ingresos del mes (suma de bookings activas), issues abiertas por prioridad, tiempo promedio de resolución en horas, y tasa de resolución esta semana vs. semana pasada.

- **Row Level Security en cada tabla** — Los propietarios solo ven y editan sus propias propiedades. Los inquilinos solo ven propiedades disponibles o donde tienen una reserva activa/confirmada. Los técnicos solo ven incidencias asignadas a ellos. Los inquilinos solo pueden crear reservas en propiedades disponibles y solo pueden cancelar sus propias reservas. Forzado por PostgreSQL, no por código de aplicación.

- **Modo demo sin Supabase** — La aplicación detecta automáticamente si las variables de entorno de Supabase están ausentes y activa un mock client in-memory con datos realistas (4 propiedades en Lima con fotos reales, 3 bookings en diferentes estados, 3 incidencias con distintas prioridades). Un reclutador puede clonar → `npm install` → `npm run dev` y ver la app completa funcionando en 60 segundos sin crear ninguna cuenta.

- **14 capas de seguridad** — `service_role` aislada exclusivamente en Edge Functions (nunca en el cliente), políticas RLS con `(select auth.uid())` optimizado, storage policies con validación de MIME type, JWT verification en todas las Edge Functions, security headers en Cloudflare Pages (CSP, X-Frame-Options, Referrer-Policy), Zod validation en frontend y Edge Functions, `npm audit` en CI.

- **42 tests automatizados** — Schemas Zod (12), hooks con TanStack Query (10), componentes React (10), utilidades (5), seguridad (5). Incluye verificación de que `service_role` no aparece en ningún archivo del cliente ni en el output del build. Coverage ≥85%.

- **Diseño visual dark-mode personalizado** — Paleta oscura no genérica: fondo `#0F1117`, cards `#1A1D2E`, acento violeta eléctrico `#6C63FF`, éxito esmeralda `#2DD4A8`, peligro coral `#FF6B6B`. Tipografía Inter para cuerpo + JetBrains Mono para valores numéricos. Sidebar colapsable con toggle guardado en localStorage. Transiciones entre páginas con View Transitions API.

---

## 🧰 Tecnologías

Python │ TypeScript │ Node.js │ React 19 FastAPI │ Express 5 │ Vite 8 │ Supabase SQLite WAL │ PostgreSQL │ BullMQ │ TanStack Query Zod │ Pydantic v2 │ Helmet │ Cloudflare Pages pytest │ Vitest │ GitHub Actions │ Docker-free


---

## 📐 Principios de Ingeniería

Estos proyectos comparten un conjunto de decisiones técnicas deliberadas:

- **Dinero siempre como enteros (centavos)** — Nunca `float`. Sin errores de precisión decimal en ningún sistema financiero o de renta.
- **Máquinas de estado forzadas en la base de datos** — Los triggers de DB son la última línea de defensa. El application code puede fallar; la DB no.
- **Idempotencia desde el diseño** — Cada operación que puede reintentarse (pagos, sincronizaciones, reservas) tiene deduplicación a nivel de DB con `UNIQUE` constraints o exclusion constraints.
- **Seguridad en capas** — Ningún proyecto depende de una sola capa de seguridad. Validación en el cliente + validación en el servidor + constraints en la DB + RLS/triggers.
- **Tests que prueban los casos difíciles** — Los suites de tests incluyen race conditions, boundary values, transiciones de estado inválidas, y ataques de seguridad. No solo el happy path.
- **Zero dependencias de producción cuando sea posible** — MaturityPulse corre con stdlib puro de Python 3.11.

---

## 📫 Contacto

- Email: willsegovia22@gmail.com
