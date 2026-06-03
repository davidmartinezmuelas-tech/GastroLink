# MEMORIA DEL TRABAJO DE FIN DE CICLO

---

## GastroLink — Aplicación Android de Pedidos con Seguimiento Nutricional e Inteligencia Artificial

---

**Ciclo Formativo:** Desarrollo de Aplicaciones Multiplataforma (2DAM)  
**Alumno:** David Martínez Muelas  
**Tutor:**  
**Centro educativo:**  
**Curso académico:** 2025–2026  
**Fecha de entrega:** Junio 2026

---

## ÍNDICE

1. [Introducción](#1-introducción)
   - 1.1 Motivación
   - 1.2 Objetivos del proyecto
   - 1.3 Alcance
2. [Análisis del sistema](#2-análisis-del-sistema)
   - 2.1 Requisitos funcionales
   - 2.2 Requisitos no funcionales
   - 2.3 Casos de uso
3. [Diseño del sistema](#3-diseño-del-sistema)
   - 3.1 Arquitectura general
   - 3.2 Arquitectura de la aplicación Android
   - 3.3 Arquitectura del servidor backend
   - 3.4 Diseño de la base de datos
   - 3.5 Diseño de la interfaz de usuario
4. [Implementación](#4-implementación)
   - 4.1 Tecnologías y herramientas utilizadas
   - 4.2 Estructura del proyecto
   - 4.3 Capa de datos
   - 4.4 Capa de dominio
   - 4.5 Capa de presentación
   - 4.6 Integración con Inteligencia Artificial
   - 4.7 Sistema de entitlements (Freemium)
   - 4.8 Exportación de datos
5. [Pruebas](#5-pruebas)
   - 5.1 Plan de pruebas
   - 5.2 Pruebas unitarias
   - 5.3 Pruebas de integración
   - 5.4 Pruebas de interfaz de usuario
6. [Despliegue](#6-despliegue)
7. [Conclusiones](#7-conclusiones)
   - 7.1 Objetivos alcanzados
   - 7.2 Dificultades encontradas
   - 7.3 Líneas de mejora futuras
8. [Bibliografía](#8-bibliografía)
9. [Anexos](#9-anexos)

---

## 1. Introducción

### 1.1 Motivación

En los últimos años, la sociedad ha experimentado un creciente interés por la alimentación saludable y el control nutricional. Sin embargo, al mismo tiempo, el uso de aplicaciones de pedidos a domicilio y en restaurantes ha crecido de forma exponencial. Estas dos realidades rara vez convergen: los sistemas de pedidos actuales no ofrecen información nutricional detallada en tiempo real, y menos aún de forma personalizada para cada usuario.

Por otro lado, la irrupción de los modelos de lenguaje de gran tamaño (LLM) como herramientas accesibles para los desarrolladores ha abierto la puerta a integrar asistentes conversacionales inteligentes en aplicaciones móviles de manera económica y eficiente.

GastroLink nace de la combinación de estas dos necesidades: **un sistema de pedidos que informa al usuario sobre el impacto nutricional de lo que consume**, enriquecido con un **asistente de inteligencia artificial** capaz de ofrecer recomendaciones personalizadas y mantener una conversación en lenguaje natural.

Adicionalmente, la vida en grupo (compañeros de piso, familias, grupos de amigos) presenta el reto de realizar pedidos conjuntos donde cada persona gestiona lo suyo de forma independiente. GastroLink implementa un **modo de pedido grupal** que permite a varios participantes construir sus propios carritos bajo un mismo pedido.

### 1.2 Objetivos del proyecto

**Objetivo general:**

Desarrollar una aplicación Android funcional que permita realizar pedidos de comida con seguimiento nutricional en tiempo real, recomendaciones personalizadas mediante IA y soporte para pedidos individuales y grupales.

**Objetivos específicos:**

1. Implementar un catálogo de platos con información nutricional detallada (calorías, proteínas, carbohidratos, grasas).
2. Desarrollar un sistema de carrito que calcule automáticamente los macronutrientes totales del pedido.
3. Crear un perfil nutricional de usuario con cálculo del TDEE (Total Daily Energy Expenditure) mediante la fórmula de Mifflin-St Jeor.
4. Implementar un modo de pedido grupal donde cada participante gestione su propio carrito e información nutricional.
5. Integrar un asistente conversacional basado en IA (Llama 3.3 70B vía Groq) accesible desde cualquier pantalla de la app.
6. Desarrollar un sistema de recomendaciones nutricionales personalizadas generadas por IA.
7. Almacenar el historial de pedidos con su información nutricional completa y permitir su exportación en formato JSON y CSV.
8. Diseñar una arquitectura limpia, mantenible y testeable siguiendo los principios de Clean Architecture y MVVM.
9. Implementar un sistema de niveles de acceso (Freemium) que diferencie funcionalidades básicas de las avanzadas.
10. Crear un servidor proxy en Node.js que gestione las comunicaciones con la API de IA de forma segura.

### 1.3 Alcance

El proyecto abarca:

- Una **aplicación Android nativa** desarrollada en Kotlin con Jetpack Compose, compatible con Android 8.0 (API 26) o superior.
- Un **servidor proxy backend** en Node.js desplegado en la nube (Render.com) que actúa como intermediario entre la app y la API de Groq.
- **13 pantallas** funcionales que cubren todo el flujo desde la selección de modo de pedido hasta el historial y las estadísticas.
- **Modo Premium Demo** que desbloquea todas las funcionalidades avanzadas sin necesidad de pasarela de pago (orientado a demostración).

Quedan fuera del alcance:

- Integración con una pasarela de pago real.
- Backend propio para gestión de restaurantes y menús en tiempo real.
- Sistema de autenticación y cuentas de usuario en servidor.
- Notificaciones push sobre el estado del pedido.

---

## 2. Análisis del sistema

### 2.1 Requisitos funcionales

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-01 | El usuario puede seleccionar entre modo de pedido individual (SOLO) y grupal (GROUP) | Alta |
| RF-02 | El usuario puede seleccionar si desea seguimiento nutricional con o sin perfil personalizado | Alta |
| RF-03 | El usuario puede crear y editar su perfil nutricional (edad, sexo, altura, peso, objetivo, nivel de actividad, alergias) | Alta |
| RF-04 | El sistema calcula el TDEE del usuario usando la fórmula de Mifflin-St Jeor | Alta |
| RF-05 | El usuario puede seleccionar la sucursal del restaurante | Media |
| RF-06 | El usuario puede navegar por el catálogo de platos y ver su información nutricional | Alta |
| RF-07 | El usuario puede añadir y eliminar platos del carrito | Alta |
| RF-08 | El carrito muestra los macronutrientes totales actualizados en tiempo real | Alta |
| RF-09 | En modo grupal, cada participante tiene su propio carrito e información nutricional | Alta |
| RF-10 | La pantalla de resumen muestra el desglose final del pedido y genera una recomendación de IA | Alta |
| RF-11 | El usuario puede acceder a un asistente conversacional de IA desde cualquier pantalla | Alta |
| RF-12 | El historial guarda todos los pedidos anteriores con su información nutricional completa | Alta |
| RF-13 | El usuario puede ver estadísticas nutricionales agregadas de sus pedidos anteriores | Media |
| RF-14 | El usuario puede exportar su historial de pedidos en formato JSON o CSV | Media |
| RF-15 | El usuario puede consultar y comparar las funcionalidades del plan gratuito y premium | Media |
| RF-16 | El usuario puede activar el modo Premium Demo desde los ajustes | Alta |
| RF-17 | El sistema restringe las funcionalidades avanzadas (IA, estadísticas, perfil nutricional) al plan premium | Alta |
| RF-18 | El usuario puede cambiar el idioma y el tema visual de la aplicación desde los ajustes | Baja |

### 2.2 Requisitos no funcionales

| ID | Requisito | Categoría |
|----|-----------|-----------|
| RNF-01 | La aplicación debe ser compatible con Android API 26 o superior | Compatibilidad |
| RNF-02 | Los cálculos nutricionales deben actualizarse en menos de 100 ms tras modificar el carrito | Rendimiento |
| RNF-03 | La API key de Groq no debe estar incluida en el código ni en el APK | Seguridad |
| RNF-04 | El servidor proxy debe autenticar las peticiones mediante token Bearer | Seguridad |
| RNF-05 | El servidor proxy debe limitar las peticiones a 30 por minuto por IP | Seguridad |
| RNF-06 | La aplicación debe funcionar sin conexión para las funciones básicas de pedido | Disponibilidad |
| RNF-07 | El historial de pedidos debe persistir entre sesiones de la aplicación | Persistencia |
| RNF-08 | La arquitectura debe separar claramente UI, lógica de negocio y acceso a datos | Mantenibilidad |
| RNF-09 | El código debe superar el análisis estático de Detekt sin errores críticos | Calidad |
| RNF-10 | El tamaño máximo de petición al proxy de IA es 20 KB | Rendimiento |

### 2.3 Casos de uso

#### Actores

- **Usuario estándar (Free):** Accede a pedidos básicos sin seguimiento nutricional ni IA.
- **Usuario Premium Demo:** Accede a todas las funcionalidades incluyendo IA y estadísticas.

#### Diagrama de casos de uso (descripción textual)

```
[Usuario Free]
  ├── Seleccionar modo de pedido (SOLO / GROUP)
  ├── Seleccionar sucursal
  ├── Navegar por el menú
  ├── Gestionar carrito
  ├── Confirmar pedido
  ├── Consultar historial de pedidos
  └── Ver planes de suscripción

[Usuario Premium Demo] (extiende Usuario Free)
  ├── Configurar perfil nutricional
  ├── Ver macronutrientes en tiempo real
  ├── Recibir recomendación de IA en el resumen
  ├── Usar asistente conversacional (chat IA)
  ├── Ver estadísticas nutricionales
  └── Exportar historial (JSON / CSV)
```

#### Descripción de casos de uso principales

**CU-01: Realizar pedido individual con seguimiento nutricional**

| Campo | Descripción |
|-------|-------------|
| Actor | Usuario Premium Demo |
| Precondición | El usuario tiene activado Premium Demo y tiene un perfil nutricional configurado |
| Flujo principal | 1. El usuario selecciona modo SOLO. 2. Selecciona modo CON_PERFIL. 3. Revisa/crea su perfil nutricional. 4. Selecciona sucursal. 5. Añade platos al carrito. 6. El sistema muestra macros en tiempo real. 7. El usuario va al resumen. 8. El sistema genera una recomendación de IA. 9. El usuario confirma el pedido. 10. El pedido se guarda en el historial. |
| Flujo alternativo | Si no hay conexión, la recomendación de IA se genera con el motor local (sin llamada al servidor). |
| Postcondición | El pedido queda registrado en Room con toda la información nutricional. |

**CU-02: Realizar pedido grupal**

| Campo | Descripción |
|-------|-------------|
| Actor | Usuario Premium Demo |
| Precondición | El usuario tiene activado Premium Demo |
| Flujo principal | 1. El usuario selecciona modo GROUP. 2. Añade participantes con nombre. 3. Cada participante selecciona sus platos en el carrito. 4. El sistema muestra los totales por participante y el total global. 5. El usuario va al resumen grupal. 6. Confirma el pedido. |
| Postcondición | Se guarda un pedido con los items y participantes asociados. |

**CU-03: Consultar asistente de IA**

| Campo | Descripción |
|-------|-------------|
| Actor | Usuario Premium Demo |
| Precondición | El usuario tiene activado Premium Demo y hay conexión a Internet |
| Flujo principal | 1. El usuario abre el chat desde el icono flotante. 2. Escribe su consulta sobre nutrición o la carta. 3. El sistema envía el mensaje al proxy Node.js. 4. El proxy reenvía al modelo Llama 3.3 70B en Groq. 5. La respuesta se muestra en el chat. |
| Flujo alternativo | Si el servidor tarda más de 30 s o falla, se muestra un mensaje de error. |

---

## 3. Diseño del sistema

### 3.1 Arquitectura general

GastroLink sigue una arquitectura de **dos componentes principales**:

```
┌─────────────────────────────────────────┐
│           Aplicación Android            │
│        (Kotlin + Jetpack Compose)       │
└─────────────────┬───────────────────────┘
                  │ HTTPS + Bearer Token
┌─────────────────▼───────────────────────┐
│        Servidor Proxy Node.js           │
│           (Render.com)                  │
└─────────────────┬───────────────────────┘
                  │ HTTPS + API Key
┌─────────────────▼───────────────────────┐
│            Groq Cloud API               │
│        (llama-3.3-70b-versatile)        │
└─────────────────────────────────────────┘
```

La razón de incluir un servidor proxy intermedio es **seguridad**: la API key de Groq nunca viaja dentro del APK ni se expone al cliente. Solo el servidor backend conoce la clave real.

### 3.2 Arquitectura de la aplicación Android

La aplicación sigue los principios de **Clean Architecture** dividida en tres capas, más una capa de modelo compartido:

```
app/
├── ui/          # Capa de presentación
│   ├── screens/       # 13 pantallas Compose
│   ├── components/    # Componentes reutilizables
│   ├── navigation/    # Grafo de navegación (19 rutas)
│   ├── theme/         # Colores, tipografía, tema Material 3
│   └── AppViewModel.kt  # Estado centralizado (AppUiState)
│
├── domain/      # Capa de dominio (lógica de negocio pura)
│   ├── NutritionCalculator.kt
│   ├── NutritionStatsCalculator.kt
│   ├── RecommendationEngineLocal.kt
│   ├── GetRecommendationUseCase.kt
│   ├── AiRecommendationService.kt  (interfaz)
│   └── EntitlementUseCase.kt
│
├── data/        # Capa de datos
│   ├── local/         # Room: entidades, DAOs, base de datos
│   ├── ai/            # Implementación del servicio IA (Ktor)
│   ├── OrderRepository.kt
│   ├── LocalJsonRepository.kt
│   ├── OrderExportRepository.kt
│   ├── EntitlementRepository.kt  (interfaz)
│   ├── DataStoreEntitlementRepository.kt
│   └── SettingsRepository.kt
│
└── model/       # Modelos de datos compartidos
    └── Models.kt
```

**Patrón MVVM:**

- La UI observe un único `StateFlow<AppUiState>` emitido por `AppViewModel`.
- El ViewModel llama a los casos de uso del dominio.
- Los casos de uso llaman a las interfaces de repositorio.
- Las implementaciones de repositorio acceden a Room, DataStore o Ktor según corresponda.

Esta separación garantiza que la **capa de dominio sea completamente independiente de Android**, lo que la hace fácilmente testeable con JUnit sin necesidad de emulador.

### 3.3 Arquitectura del servidor backend

El servidor es una aplicación **Node.js con Express** con la siguiente estructura:

```
server/
├── src/
│   └── index.js      # Punto de entrada único (~513 líneas)
├── package.json
├── .env.example
└── README.md
```

**Endpoints expuestos:**

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/health` | Estado del servidor |
| POST | `/ai/recommendation` | Genera recomendación nutricional (2 frases) |
| POST | `/ai/chat` | Chat multi-turno con el asistente |

**Middleware aplicado (en orden):**

1. `cors` — permite solo orígenes configurados
2. `express-rate-limit` — 30 req/min por IP
3. Validación de token Bearer
4. Validación del tamaño del cuerpo (máx. 20 KB)
5. Sanitización de entrada
6. Llamada a Groq API
7. Truncado de salida

### 3.4 Diseño de la base de datos

La base de datos local usa **Room** (SQLite). El esquema es el siguiente:

```
┌──────────────────────────────────────┐
│              OrderEntity             │
├──────────────────────────────────────┤
│ id (PK, UUID)                        │
│ orderMode (SOLO | GROUP)             │
│ nutritionMode (WITH | WITHOUT)       │
│ branchId                             │
│ branchName                           │
│ createdAt (timestamp)                │
│ confirmedAt (timestamp)              │
└──────────────┬───────────────────────┘
               │ 1:N
┌──────────────▼───────────────────────┐
│            OrderItemEntity           │
├──────────────────────────────────────┤
│ id (PK, autoincrement)               │
│ orderId (FK → OrderEntity)           │
│ dishId                               │
│ dishName                             │
│ kcal                                 │
│ proteinG                             │
│ carbsG                               │
│ fatG                                 │
│ quantity                             │
│ participantId (nullable, GROUP mode) │
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│          ParticipantEntity           │
├──────────────────────────────────────┤
│ id (PK, UUID)                        │
│ orderId (FK → OrderEntity)           │
│ name                                 │
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│            ProfileEntity             │
├──────────────────────────────────────┤
│ id (PK, constante "solo_profile")    │
│ age                                  │
│ sex (FEMALE | MALE | OTHER)          │
│ heightCm                             │
│ weightKg                             │
│ goal (MAINTAIN | LOSE | GAIN)        │
│ activityLevel (LOW | MEDIUM | HIGH)  │
│ allergies (texto libre)              │
└──────────────────────────────────────┘
```

**Relaciones definidas en `OrderRelations`:**

- Un `OrderEntity` tiene N `OrderItemEntity` (relación embebida).
- Un `OrderEntity` tiene N `ParticipantEntity` (solo en modo GROUP).
- Existe un único `ProfileEntity` con clave fija para el perfil del usuario.

### 3.5 Diseño de la interfaz de usuario

La interfaz utiliza **Material Design 3** con un sistema de diseño premium propio. Las pantallas principales son:

| Pantalla | Ruta | Descripción |
|----------|------|-------------|
| StartModeScreen | `start_mode` | Selección SOLO / GROUP |
| NutritionModeScreen | `nutrition_mode` | Con o sin perfil nutricional |
| ProfileScreen | `profile` | Creación y edición del perfil |
| BranchScreen | `branch` | Selección de sucursal |
| MenuScreen | `menu` | Catálogo de platos |
| CartScreen | `cart` | Gestión del carrito y macros en tiempo real |
| SummaryScreen | `summary` | Resumen del pedido + recomendación IA |
| ChatScreen | `chat` | Asistente conversacional IA |
| OrderHistoryScreen | `history` | Listado de pedidos anteriores |
| OrderDetailScreen | `detail/{orderId}` | Detalle de un pedido con nutrición |
| StatsScreen | `stats` | Estadísticas nutricionales globales |
| PlansScreen | `plans` | Comparativa Free vs Premium |
| SettingsScreen | `settings` | Ajustes de la aplicación |

El **flujo de navegación principal** es:

```
StartMode → NutritionMode → Profile (opcional) → Branch → Menu → Cart → Summary
                                                                         ↓
                                              History ← ← ← ← ← ← ← ← ─┘
```

El **ChatScreen** es accesible como overlay desde cualquier pantalla mediante un botón flotante.

---

## 4. Implementación

### 4.1 Tecnologías y herramientas utilizadas

#### Aplicación Android

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| Kotlin | 2.0 | Lenguaje principal |
| Jetpack Compose | BOM latest | Framework de UI declarativa |
| Material Design 3 | latest | Sistema de diseño visual |
| Android Jetpack Navigation | 2.8.0 | Navegación entre pantallas |
| Room | 2.6.1 | Base de datos local (SQLite) |
| DataStore Preferences | 1.1.1 | Almacenamiento clave-valor (ajustes, entitlements) |
| Ktor Client | 2.3.12 | Cliente HTTP para llamadas al proxy IA |
| Coil Compose | 2.6.0 | Carga de imágenes con caché |
| Detekt | 1.23.6 | Análisis estático del código |
| KSP | 1.9.24 | Procesador de anotaciones (Room) |
| JUnit 4 | 4.13.2 | Pruebas unitarias |
| kotlinx-coroutines-test | 1.8.1 | Pruebas de código asíncrono |
| Min SDK | API 26 | Android 8.0 Oreo o superior |
| Target SDK | API 35 | Android 15 |
| JDK | 17 | Versión de Java requerida |

#### Servidor Backend

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| Node.js | 18+ | Runtime del servidor |
| Express.js | 4.21.2 | Framework HTTP |
| openai (SDK) | 4.104.0 | Cliente para Groq API (compatible OpenAI) |
| express-rate-limit | 7.5.0 | Limitación de peticiones |
| Groq | — | Proveedor LLM en la nube |
| llama-3.3-70b-versatile | — | Modelo de lenguaje utilizado |
| Render.com | — | Plataforma de despliegue |

#### Herramientas de desarrollo

| Herramienta | Uso |
|-------------|-----|
| Android Studio | IDE principal para el desarrollo Android |
| Visual Studio Code | Desarrollo del servidor Node.js |
| Git + GitHub | Control de versiones y repositorio remoto |
| Gradle (Kotlin DSL) | Sistema de construcción del proyecto Android |
| npm | Gestión de dependencias del servidor |

### 4.2 Estructura del proyecto

```
GastroLink/
├── app/                          # Módulo Android
│   ├── src/main/
│   │   ├── java/.../gastrolink/  # Código fuente Kotlin
│   │   └── assets/              # Datos JSON locales
│   ├── src/test/                 # Pruebas unitarias (JVM)
│   ├── src/androidTest/          # Pruebas de integración (Device)
│   └── build.gradle.kts
├── server/                       # Servidor Node.js
│   ├── src/index.js
│   └── package.json
├── assets/sample_data/           # Datos de ejemplo
│   ├── dishes.json               # 20 platos con información nutricional
│   └── branches.json             # Sucursales del restaurante
├── config/detekt/detekt.yml      # Reglas de calidad de código
├── docs/                         # Documentación del proyecto
│   ├── memoria_tfg.md            # Este documento
│   ├── decisions/                # Decisiones de arquitectura (ADR)
│   │   ├── 0001-architecture.md
│   │   └── 0002-premium.md
│   └── privacy.md
├── build.gradle.kts              # Configuración raíz de Gradle
├── settings.gradle.kts
└── README.md
```

### 4.3 Capa de datos

#### Base de datos Room

La base de datos se define en `GastroLinkDatabase.kt` e incluye cuatro entidades: `OrderEntity`, `OrderItemEntity`, `ParticipantEntity` y `ProfileEntity`. Las operaciones están encapsuladas en `OrderDao`, que expone funciones `suspend` para operaciones asíncronas y `Flow` para observar cambios reactivos.

```kotlin
// Ejemplo: insertar un pedido completo con sus ítems
@Transaction
suspend fun saveOrderWithItems(
    order: OrderEntity,
    items: List<OrderItemEntity>,
    participants: List<ParticipantEntity>
)
```

#### DataStore

Se utiliza `DataStore<Preferences>` en lugar de `SharedPreferences` para almacenar:

- El flag de activación del modo Premium Demo.
- Las preferencias de idioma y tema visual.

Su acceso está encapsulado en `AppDataStore` y `DataStoreEntitlementRepository`.

#### Carga del catálogo local

Los platos y sucursales se cargan desde archivos JSON en la carpeta `assets/` mediante `LocalJsonRepository`. Esto permite que la aplicación funcione sin conexión para la funcionalidad básica de pedido.

#### Repositorio de exportación

`OrderExportRepository` convierte los datos de un pedido a formato JSON o CSV utilizando constructores de cadenas de texto, sin dependencias externas.

### 4.4 Capa de dominio

La capa de dominio contiene **lógica de negocio pura en Kotlin**, sin ninguna dependencia del framework Android. Esto es fundamental para poder testearla con JUnit sin necesidad de emulador.

#### NutritionCalculator

Calcula los totales nutricionales del carrito:

```kotlin
fun calculateTotals(items: List<CartItem>): NutritionTotals
fun calculateTotalsForParticipant(items: List<CartItem>, participantId: String): NutritionTotals
```

También calcula el **TDEE** usando la **fórmula de Mifflin-St Jeor**:

```
Hombres:   BMR = (10 × peso_kg) + (6.25 × altura_cm) − (5 × edad) + 5
Mujeres:   BMR = (10 × peso_kg) + (6.25 × altura_cm) − (5 × edad) − 161
```

El BMR se multiplica por el factor de actividad (1.2, 1.55 o 1.725) y se ajusta según el objetivo del usuario (−500 kcal para perder peso, +300 kcal para ganar músculo).

#### RecommendationEngineLocal

Motor de recomendaciones basado en reglas locales, usado como **fallback** cuando no hay conexión a Internet. Analiza los macros del pedido respecto al TDEE y genera un texto de recomendación sin necesidad de llamada remota.

#### GetRecommendationUseCase

Caso de uso que decide si usar el motor local o la IA remota según la disponibilidad de red y el nivel de entitlement del usuario:

```kotlin
suspend fun execute(request: RecommendationRequest): RecommendationResult
```

#### EntitlementUseCase

Centraliza las decisiones sobre qué funcionalidades están disponibles según el entitlement del usuario:

```kotlin
fun canUseAi(entitlement: Entitlement): Boolean
fun canUseNutritionTracking(entitlement: Entitlement): Boolean
fun canViewStats(entitlement: Entitlement): Boolean
```

### 4.5 Capa de presentación

#### AppViewModel y AppUiState

El estado de toda la aplicación se centraliza en un único `AppUiState` observado por todas las pantallas. El `AppViewModel` (~1.048 líneas) gestiona:

- El modo de pedido actual (SOLO / GROUP).
- El modo nutricional (CON / SIN perfil).
- Los participantes y sus carritos individuales.
- El estado de la recomendación IA.
- El historial de conversación del chat.
- El estado de las pantallas de historial y estadísticas.
- El nivel de entitlement del usuario.

#### Navegación

El grafo de navegación está definido en `AppNavGraph.kt` con 19 rutas. Se utiliza `NavHostController` de Jetpack Navigation Compose. Las rutas están tipadas como constantes en `AppRoute`.

#### Componentes reutilizables

`GastroComponents.kt` contiene los componentes del sistema de diseño:

- `GastroCard` — tarjeta con estilo premium.
- `MacroChip` — chip visual para mostrar un macronutriente.
- `NutritionBar` — barra de progreso nutricional.
- `GastroPrimaryButton`, `GastroSecondaryButton`.
- `ParticipantSelector` — selector de participante en modo grupal.

#### Tema visual

El tema implementa **Material Design 3** con esquemas de color personalizados para modo claro y oscuro, definidos en `Theme.kt` y `Color.kt`.

### 4.6 Integración con Inteligencia Artificial

#### Flujo de una petición de recomendación

```
1. Usuario llega a SummaryScreen
2. AppViewModel llama a GetRecommendationUseCase
3. El caso de uso verifica entitlement y conectividad
4. Si Premium + conexión → AiRecommendationServiceImpl
5. AiRecommendationServiceImpl construye el payload con Ktor
6. POST https://gastrolink-proxy.onrender.com/ai/recommendation
   Headers: Authorization: Bearer <token>
   Body: { orderMode, nutritionMode, totals, dishes[], profile? }
7. El proxy valida el token y reenvía a Groq con el prompt del sistema
8. Groq devuelve la recomendación (máx. 2 frases, ~280 caracteres)
9. La respuesta se muestra en SummaryScreen
```

#### Prompt del sistema para recomendaciones

El servidor construye un prompt del sistema con las instrucciones para Groq, incluyendo:

- El contexto nutricional del pedido (macros totales, platos seleccionados).
- El perfil del usuario si está disponible (objetivo, TDEE calculado).
- Restricciones de longitud y formato de la respuesta.

#### Flujo del chat conversacional

El chat mantiene el historial de mensajes en `AppUiState.chatMessages` y lo envía completo en cada petición para que el modelo tenga contexto. El servidor lo reenvía a Groq como array de mensajes con roles `user`/`assistant`.

#### Seguridad del token

El token del proxy (`AI_PROXY_TOKEN`) se incluye en el código Android solo para el entorno de desarrollo/demo. En una versión de producción real, este token se obtendría de un servidor de autenticación tras el login del usuario.

### 4.7 Sistema de entitlements (Freemium)

El sistema de niveles de acceso está completamente abstraído detrás de interfaces:

```
Entitlement (enum): FREE | PREMIUM_DEMO

EntitlementRepository (interfaz)
    └── DataStoreEntitlementRepository (implementación)
            └── DataStore<Preferences>

EntitlementUseCase
    └── Consulta EntitlementRepository y decide si el acceso está permitido
```

Las pantallas consultan `AppUiState.entitlement` para mostrar u ocultar elementos. Si un usuario Free intenta acceder a una función premium, es redirigido a `PlansScreen`.

Este diseño permite en el futuro reemplazar `DataStoreEntitlementRepository` por una implementación que consulte un servidor de pagos real (Google Play Billing, Stripe, etc.) sin modificar ninguna capa superior.

### 4.8 Exportación de datos

El usuario puede exportar su historial completo desde `OrderHistoryScreen`. `OrderExportRepository` genera dos formatos:

**JSON:** Estructura jerárquica completa con todos los campos del pedido y la información nutricional de cada ítem.

**CSV:** Formato tabular con una fila por ítem de pedido, incluyendo las columnas de macronutrientes. Ideal para importar en Excel o Google Sheets.

El archivo generado se comparte mediante el sistema de compartir de Android (`Intent.ACTION_SEND`), gestionado por `ExportShareHelper`.

---

## 5. Pruebas

### 5.1 Plan de pruebas

Las pruebas se organizan en tres niveles siguiendo la **pirámide de pruebas**:

| Nivel | Tipo | Herramienta | Ubicación |
|-------|------|-------------|-----------|
| Base | Pruebas unitarias | JUnit 4 + coroutines-test | `src/test/` |
| Medio | Pruebas de integración | Espresso + Room in-memory | `src/androidTest/` |
| Alto | Pruebas de UI | Compose Test | `src/androidTest/` |

El foco principal está en la **capa de dominio**, ya que contiene la lógica más crítica y es independiente de Android.

### 5.2 Pruebas unitarias

Se han implementado **5 ficheros de pruebas unitarias** con un total de **49 casos de prueba**:

#### NutritionCalculatorTest

Verifica los cálculos nutricionales en todos los escenarios:

| Caso de prueba | Descripción |
|---------------|-------------|
| `emptyCartReturnsZeroTotals` | Carrito vacío devuelve todos los macros a cero |
| `singleItemTotals` | Un ítem con cantidades correctas |
| `multipleItemsAreAggregated` | Múltiples ítems suman correctamente |
| `participantTotalsOnlyCountTheirItems` | En modo grupal, cada participante solo ve sus items |
| `tdeeMaintainGoal_Male` | TDEE correcto para hombre con objetivo de mantenimiento |
| `tdeeLoseWeightGoal_Female` | TDEE correcto para mujer con objetivo de pérdida de peso |
| `tdeeGainMuscleGoal_Other` | TDEE correcto para género otro con objetivo de ganar músculo |
| `tdeeHighActivity` | Multiplicador de actividad alta aplicado correctamente |
| ... | (hasta 49 casos) |

```kotlin
@Test
fun `empty cart returns zero nutrition totals`() {
    val result = NutritionCalculator.calculateTotals(emptyList())
    assertEquals(0, result.kcal)
    assertEquals(0f, result.proteinG)
    assertEquals(0f, result.carbsG)
    assertEquals(0f, result.fatG)
}
```

#### NutritionStatsCalculatorTest

Verifica el cálculo de estadísticas agregadas sobre múltiples pedidos históricos: medias, máximos, totales acumulados y tendencias.

#### RecommendationEngineLocalTest

Verifica que el motor local de recomendaciones devuelve textos coherentes según diferentes combinaciones de macros y perfil de usuario (déficit calórico, superávit, desequilibrio de proteínas, etc.).

#### GetRecommendationUseCaseTest

Verifica la orquestación del caso de uso:

- Cuando el entitlement es FREE, no se llama al servicio IA.
- Cuando el entitlement es PREMIUM_DEMO y hay conexión, se llama al servicio IA.
- Cuando el servicio IA falla, se usa el motor local como fallback.
- El resultado se propaga correctamente a la capa superior.

Usa **mocks** de las interfaces `AiRecommendationService` y `EntitlementRepository` para aislar el caso de uso.

#### OrderExportRepositoryTest

Verifica que los ficheros JSON y CSV generados tienen el formato correcto, incluyen todos los campos esperados y manejan correctamente los casos extremos (pedidos sin items, pedidos grupales con múltiples participantes).

### 5.3 Pruebas de integración

#### OrderDaoTest

Prueba las operaciones de base de datos sobre una instancia **in-memory** de Room:

| Caso de prueba | Descripción |
|---------------|-------------|
| `insertAndRetrieveOrder` | Insertar un pedido y recuperarlo con sus items |
| `insertGroupOrderWithParticipants` | Pedido grupal con múltiples participantes |
| `getOrderHistory` | Listar pedidos ordenados por fecha |
| `deleteOrder` | Eliminar un pedido y verificar que sus items en cascada también se borran |
| `upsertProfile` | Actualizar el perfil nutricional |

### 5.4 Pruebas de interfaz de usuario

Se han diseñado pruebas de interfaz con **Jetpack Compose Testing** para los flujos críticos:

- Navegación del flujo completo de pedido individual.
- Verificación de que las funciones premium están bloqueadas en modo FREE.
- Comprobación de que los macros se actualizan al añadir/eliminar items del carrito.

Las pruebas de UI requieren un emulador o dispositivo físico y se ejecutan con `./gradlew connectedAndroidTest`.

---

## 6. Despliegue

### Aplicación Android

**Requisitos previos:**
- Android Studio Hedgehog (2023.1) o superior
- JDK 17
- Dispositivo o emulador con Android 8.0 (API 26) o superior

**Pasos para ejecutar el proyecto:**

```bash
# 1. Clonar el repositorio
git clone https://github.com/davidmartinezmuelas-tech/GastroLink.git

# 2. Abrir en Android Studio
# File → Open → seleccionar la carpeta GastroLink

# 3. Esperar a que Gradle sincronice las dependencias

# 4. Ejecutar en emulador o dispositivo
# Run → Run 'app'  (o Shift+F10)
```

Para desbloquear las funcionalidades premium en la demo: **Ajustes → Premium Demo → Activar**.

### Servidor proxy Node.js (local)

```bash
cd server
npm install
cp .env.example .env
# Editar .env con GROQ_API_KEY y AI_PROXY_TOKEN
npm run dev   # Modo desarrollo con hot-reload
```

### Servidor proxy Node.js (producción — Render.com)

El servidor está desplegado en Render.com como un **Web Service** conectado al repositorio de GitHub. Los despliegues son automáticos al hacer push a la rama `main`.

**Variables de entorno en Render:**

| Variable | Descripción |
|----------|-------------|
| `GROQ_API_KEY` | Clave de la API de Groq |
| `AI_PROXY_TOKEN` | Token de autenticación para la app Android |
| `NODE_ENV` | `production` |
| `TRUST_PROXY` | `true` (Render usa reverse proxy) |

**Nota:** Render.com en el plan gratuito pone el servicio en suspensión tras 15 minutos de inactividad. La primera petición después de este período puede tardar 20-30 segundos en despertar el servidor. Las peticiones sucesivas son inmediatas.

### Ejecución de pruebas

```bash
# Pruebas unitarias (JVM, sin emulador)
./gradlew test

# Pruebas de integración y UI (requiere emulador o dispositivo)
./gradlew connectedAndroidTest

# Análisis estático de código
./gradlew detekt
```

---

## 7. Conclusiones

### 7.1 Objetivos alcanzados

Todos los objetivos definidos al inicio del proyecto han sido completados satisfactoriamente:

- Se ha desarrollado una aplicación Android nativa completamente funcional con 13 pantallas y un flujo de pedido completo.
- El seguimiento nutricional en tiempo real funciona correctamente tanto en modo individual como grupal.
- El cálculo del TDEE mediante la fórmula de Mifflin-St Jeor está implementado y verificado mediante pruebas unitarias.
- La integración con la IA (Groq + Llama 3.3 70B) funciona de extremo a extremo, con fallback local para situaciones sin conexión.
- El historial de pedidos persiste entre sesiones y se puede exportar en JSON y CSV.
- La arquitectura limpia permite testear la lógica de negocio sin emulador.
- El servidor proxy protege la API key de Groq y añade seguridad mediante autenticación y rate limiting.
- El sistema de entitlements permite una experiencia freemium con una ruta clara hacia la monetización.

### 7.2 Dificultades encontradas

**Gestión del estado en un ViewModel centralizado**

Concentrar todo el estado de la app en un único `AppViewModel` con `AppUiState` simplifica la arquitectura pero hace que el ViewModel crezca mucho (~1.048 líneas). Mantener el estado coherente entre pantallas (especialmente en el modo grupal con múltiples participantes y carritos) requirió un diseño cuidadoso de los flujos de datos.

**Integración de Ktor con la serialización**

Configurar correctamente `Ktor Client` con el plugin de serialización Gson y el manejo de errores HTTP en Android requirió varias iteraciones. Los errores de red deben convertirse en resultados tipados (`RepositoryResult`) para no propagar excepciones hasta la UI.

**Servidor en Render (plan gratuito) y latencia de arranque**

El tiempo de "cold start" del servidor gratuito en Render hace que las primeras peticiones sean lentas. La solución fue añadir un `GET /health` en la pantalla de inicio que despierta el servidor en segundo plano mientras el usuario navega por el menú.

**Pruebas de código asíncrono con corrutinas**

Testear funciones `suspend` requiere el uso de `runTest` de `kotlinx-coroutines-test` y la creación de `TestCoroutineDispatcher`. Además, mockear las interfaces de repositorio sin usar frameworks de mocking pesados (como Mockito) llevó a crear implementaciones de prueba a mano (`FakeRepository`).

**Diseño del sistema de entitlements**

Diseñar un sistema que fuera fácil de usar en la UI pero que centralizara toda la lógica de acceso en el dominio requirió varias refactorizaciones. La solución final con `EntitlementUseCase` e interfaces de repositorio resultó ser la más limpia y testeable.

### 7.3 Líneas de mejora futuras

Las siguientes funcionalidades quedan identificadas como trabajo futuro para una versión más completa del producto:

1. **Autenticación real de usuarios** — Implementar registro, login y sesiones mediante Firebase Authentication o un backend propio, para que el historial y el perfil sean persistentes entre dispositivos.

2. **Backend propio de restaurante** — Reemplazar los datos JSON estáticos por una API REST real que gestione el menú, las sucursales y la disponibilidad de platos en tiempo real.

3. **Pasarela de pago real** — Integrar Google Play Billing para que el plan Premium sea de pago real, sustituyendo el modo "Premium Demo".

4. **Onboarding** — Añadir pantallas de bienvenida que expliquen las funcionalidades al primer usuario.

5. **Notificaciones** — Notificaciones push sobre el estado del pedido o recordatorios nutricionales.

6. **Internacionalización** — Traducir la aplicación a otros idiomas (actualmente el código está preparado pero solo hay strings en español e inglés).

7. **Widget de Android** — Mostrar un resumen del progreso nutricional del día en el escritorio del teléfono.

8. **Sincronización con wearables** — Integración con Wear OS o Google Fit para enviar datos de nutrición.

---

## 8. Bibliografía

**Documentación oficial:**

- Android Developers. *Jetpack Compose.* https://developer.android.com/compose
- Android Developers. *Room Persistence Library.* https://developer.android.com/training/data-storage/room
- Android Developers. *DataStore.* https://developer.android.com/topic/libraries/architecture/datastore
- JetBrains. *Ktor Client Documentation.* https://ktor.io/docs/client-create-new-application.html
- Kotlin Language. *Coroutines Guide.* https://kotlinlang.org/docs/coroutines-guide.html
- Google. *Material Design 3.* https://m3.material.io/

**Arquitectura y patrones:**

- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Google. *Guide to app architecture.* https://developer.android.com/topic/architecture
- Fowler, Martin. *Patterns of Enterprise Application Architecture.* Addison-Wesley, 2002.

**Nutrición y fórmulas:**

- Mifflin, M. D., et al. "A new predictive equation for resting energy expenditure in healthy individuals." *The American Journal of Clinical Nutrition*, 51(2), 241-247. 1990.
- Organización Mundial de la Salud (OMS). *Necesidades de energía y proteínas.* Serie de informes técnicos, 724. 1985.

**Inteligencia Artificial:**

- Groq. *Groq API Documentation.* https://console.groq.com/docs/overview
- Meta AI. *Llama 3.3 70B Model Card.* https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct

**Node.js y backend:**

- Express.js. *Official Documentation.* https://expressjs.com/
- npm. *express-rate-limit.* https://www.npmjs.com/package/express-rate-limit
- Render.com. *Deploy a Node.js App.* https://docs.render.com/deploy-node-express-app

**Herramientas de calidad:**

- Detekt. *Static Code Analysis for Kotlin.* https://detekt.dev/

---

## 9. Anexos

### Anexo A — Decisiones de arquitectura (ADR)

Las decisiones de arquitectura más importantes del proyecto están documentadas en formato ADR (Architecture Decision Record) en la carpeta `docs/decisions/`:

**ADR-0001: Clean Architecture con MVVM**

Se eligió Clean Architecture con separación en tres capas (UI, Domain, Data) para:
- Aislar la lógica de negocio del framework Android y hacerla testeable.
- Facilitar la evolución futura hacia un backend propio sin reescribir la lógica de dominio.
- Seguir las recomendaciones oficiales de Google para aplicaciones Android de tamaño medio-grande.

**ADR-0002: Sistema de entitlements con interfaz de repositorio**

Se optó por abstraer el almacenamiento del nivel de acceso detrás de una interfaz `EntitlementRepository` para:
- Permitir cambiar la implementación (DataStore → servidor de pagos) sin tocar la lógica de negocio.
- Centralizar todas las decisiones de acceso en `EntitlementUseCase`, evitando condicionales dispersos por la UI.
- Facilitar el testing con implementaciones falsas (`FakeEntitlementRepository`).

### Anexo B — Formato del catálogo de platos

Los platos se cargan desde `assets/sample_data/dishes.json`. El formato de cada entrada es:

```json
{
  "id": "dish_001",
  "name": "Ensalada César",
  "kcal": 320,
  "proteinG": 18.5,
  "carbsG": 12.0,
  "fatG": 22.0,
  "ingredients": "Lechuga romana, pollo a la plancha, crutones, queso parmesano, aderezo César",
  "imageUrl": "https://..."
}
```

El catálogo incluye **20 platos** que cubren diferentes categorías: entrantes, ensaladas, platos principales, postres y bebidas, con un rango calórico de 85 kcal (infusión) a 850 kcal (hamburguesa doble).

### Anexo C — Variables de entorno del servidor

El archivo `.env.example` del servidor documenta todas las variables necesarias:

```bash
# API key de Groq (obtener en console.groq.com)
GROQ_API_KEY=gsk_xxxxxxxxxxxx

# Token secreto que la app Android usa para autenticarse con el proxy
AI_PROXY_TOKEN=tu_token_secreto_aqui

# Entorno (development | production)
NODE_ENV=development

# true si el servidor está detrás de un reverse proxy (Render, Nginx, etc.)
TRUST_PROXY=false

# Puerto del servidor (Render lo asigna automáticamente en producción)
PORT=3000
```

### Anexo D — Comandos de desarrollo frecuentes

```bash
# Compilar y ejecutar en emulador conectado
./gradlew installDebug

# Ejecutar solo las pruebas unitarias del dominio
./gradlew :app:testDebugUnitTest --tests "*.NutritionCalculatorTest"

# Generar informe de análisis estático
./gradlew detekt

# Ver informe HTML de pruebas
open app/build/reports/tests/testDebugUnitTest/index.html

# Iniciar servidor en modo desarrollo
cd server && npm run dev

# Ver logs del servidor en producción (requiere Render CLI)
render logs --service gastrolink-proxy
```

### Anexo E — Glosario

| Término | Definición |
|---------|------------|
| **TDEE** | Total Daily Energy Expenditure. La cantidad total de calorías que una persona quema al día, incluyendo metabolismo basal y actividad física. |
| **BMR** | Basal Metabolic Rate. Las calorías que el cuerpo necesita en reposo absoluto para mantener las funciones vitales. |
| **Macronutrientes** | Los tres nutrientes principales que aportan energía: proteínas, carbohidratos y grasas. |
| **LLM** | Large Language Model. Modelo de lenguaje de gran escala entrenado con enormes cantidades de texto, capaz de generar texto coherente y responder preguntas. |
| **Groq** | Empresa que ofrece inferencia de LLMs en la nube con alta velocidad y bajo coste mediante hardware especializado (LPU). |
| **Clean Architecture** | Patrón de arquitectura de software que divide la aplicación en capas concéntricas (UI, Dominio, Datos), con las dependencias apuntando siempre hacia el centro. |
| **MVVM** | Model-View-ViewModel. Patrón de presentación donde el ViewModel expone el estado de la UI y la View lo observa reactivamente. |
| **Room** | Biblioteca de persistencia de Android que proporciona una capa de abstracción sobre SQLite. |
| **DataStore** | API de Android para almacenamiento de datos clave-valor, sustituta moderna de SharedPreferences. |
| **Jetpack Compose** | Framework moderno de Android para construir interfaces de usuario de forma declarativa en Kotlin. |
| **Entitlement** | Nivel de acceso de un usuario a las funcionalidades de la aplicación (Free, Premium). |
| **ADR** | Architecture Decision Record. Documento que registra una decisión arquitectónica importante, su contexto y las alternativas consideradas. |
| **Detekt** | Herramienta de análisis estático de código Kotlin que detecta olores de código, complejidad excesiva y problemas de estilo. |
| **KSP** | Kotlin Symbol Processing. API de Kotlin para procesamiento de anotaciones en tiempo de compilación, más rápida que KAPT. |
| **Rate limiting** | Técnica de seguridad que limita el número de peticiones que un cliente puede hacer a un servidor en un período de tiempo. |
| **Cold start** | Tiempo que tarda un servidor en arrancar desde un estado detenido cuando recibe su primera petición. |

---

*Memoria del Trabajo de Fin de Ciclo — GastroLink*  
*Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma (2DAM)*  
*Curso 2025–2026*
