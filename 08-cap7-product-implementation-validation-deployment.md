<div style="page-break-before: always;"></div>

# Capítulo VII: Product Implementation, Validation & Deployment

## 7.1. Software Configuration Management.

La gestión de configuración de Smart Stay define cómo se prepara el entorno de desarrollo, cómo se versiona el código, qué convenciones se siguen y cómo se construye, empaqueta y ejecuta la solución. El backend está compuesto por **siete microservicios en ASP.NET Core (.NET 9)**: IAM, Accommodations, Bookings, Payments, Profiles, Analytics y Concierge. Se ejecutan como contenedores Docker detrás de un gateway **Nginx**, con mensajería en **ActiveMQ** y persistencia en **MySQL**. Los clientes son una aplicación Android nativa (Kotlin) para el staff operativo y una aplicación Flutter para el huésped.

### 7.1.1. Software Development Environment Configuration.

**Project Management**

Para la gestión del proyecto se emplearon herramientas de comunicación, planificación y control de versiones. Se creó la organización **1ASI0728-9077-SmartStay-Movildev** en GitHub para centralizar los repositorios y coordinar el trabajo colaborativo.

| Actividad | Herramienta |
|---|---|
| Organización del trabajo y repositorios | GitHub (organización del equipo) |
| Reuniones | Discord |
| Comunicación | WhatsApp |
| Planificación y asignación de tareas | Trello |
| Gestión de Product Backlog y Sprint Backlog | Trello |
| Control de versiones | Git con GitFlow |

**Enlaces:** [GitHub](https://github.com/1ASI0728-9077-SmartStay-Movildev) · [Discord](https://discord.com/) · [Trello](https://trello.com/)

**Trello como soporte a Scrum.** El tablero usa las listas *Product Backlog* (User Stories priorizadas), *Sprint Backlog*, *To Do*, *In Process*, *To Review* y *Done*. Cada tarjeta incluye:

- Identificador de la User Story o Engineering Task (por ejemplo `US-24`, `UT-01`).
- Descripción, responsables, checklist de subtareas y fecha límite.
- Estimación de 4 a 8 horas por Engineering Task.
- Etiquetas: `Frontend`, `Backend`, `Documentation`, `Bug`, `Enhancement` y `High Priority`.
- Adjuntos (mockups, diagramas) y enlaces a los Pull Requests relacionados.

Flujo de trabajo del Sprint:

1. **Sprint Planning:** las User Stories pasan del Product Backlog al Sprint Backlog y se descomponen en Engineering Tasks con responsable y estimación.
2. **Desarrollo diario:** cada miembro mueve sus tareas de *To Do* a *In Process* y actualiza el avance con comentarios y checklists.
3. **Code Review:** al terminar, la tarea pasa a *To Review*. Otro miembro la valida y la mueve a *Done*, o la devuelve a *In Process* si requiere cambios.
4. **Sprint Review:** se verifica que todas las tareas del Sprint estén en *Done*, se documenta el resultado y se prepara el siguiente Sprint Backlog.

Métricas de seguimiento: burndown chart manual, velocity al cerrar cada Sprint y porcentaje de tareas completadas frente a las planificadas.

![sprint_trello](assets/images/cap6/trello.jpg)
**Evidencia por incorporar:** capturas o enlaces del tablero de los sprints 1 y 2.

![sprint_trello](assets/images/cap6/trello2.jpg)
*Tablero Trello del Sprint 2 con Engineering Tasks en progreso*

**Requirement Management**

Trello se usó para la gestión visual de tareas. **UXPressia** sirvió para elaborar *User Personas*, *Empathy Maps*, *Journey Maps* y *Lean UX Canvas*, y **Miro** para construir los escenarios *As-Is* y *To-Be*.

**Enlaces:** [Trello](https://trello.com/) · [UXPressia](https://uxpressia.com/) · [Miro](https://miro.com/es/)

**Product UX/UI Design**

El equipo utilizó **Figma** para crear *wireframes*, *mockups* y *prototipos interactivos*, validando las propuestas de diseño antes de su implementación, con principios de usabilidad y diseño centrado en el usuario.

**Enlace:** [Figma](https://www.figma.com/)

**Software Development**

| Componente | Tecnología | Herramienta |
|---|---|---|
| Aplicación web | Vue 3, JavaScript, Vite 8, Vue Router, Pinia, Axios, PrimeVue, vue-i18n, Chart.js y Three.js (visores 3D/360°) | Node.js (22.12+ o 20.19+) y npm |
| Aplicación móvil del huésped | React Native 0.88 con Expo SDK 58, React 19 y TypeScript (modo estricto); `react-native-webview` y `@react-native-community/netinfo` | Node.js, npm, Expo CLI, Expo Go y EAS Build |
| Visores 3D y 360° (móvil) | Three.js ejecutado dentro de una `WebView` (se carga desde el CDN jsDelivr) | `src/viewer/html.ts` |
| Backend (microservicios) | C# y ASP.NET Core (.NET 9), Entity Framework Core 9 con Pomelo MySQL, JWT Bearer, Polly y Swagger (Swashbuckle) | JetBrains Rider |
| Aplicación web | Vue 3, JavaScript, Vite, Vue Router, Pinia, Axios, PrimeVue, vue-i18n y Three.js | Node.js y npm |
| Backend (microservicios) | C# y ASP.NET Core (.NET 9), Entity Framework Core, Swagger (Swashbuckle) | JetBrains Rider |
| Base de datos | MySQL alojada en filess.io (una sola base compartida; cada servicio usa sus propias tablas e historial de migraciones) | Contenedor `migrate` |
| Mensajería asíncrona | Apache ActiveMQ Classic 5.18 (cliente Apache.NMS.ActiveMQ) | Consola web (puerto 8161) |
| Gateway | Nginx 1.25 (reverse proxy) | Configuración en `deploy/nginx/nginx.conf` |
| Asistente inteligente | Servicio Concierge con la API de DeepSeek (opcional, con respaldo si no hay clave) | Variable `DEEPSEEK_API_KEY` |
| Contenedores | Docker y Docker Compose v2 | Docker Desktop |
| Autenticación de la API | JWT emitido por el servicio IAM | — |

Para ejecutar el backend no es necesario instalar .NET ni MySQL en el equipo, porque todo se compila dentro de Docker.

**Enlaces:** [Node.js](https://nodejs.org/) · [Vue](https://vuejs.org/) · [Vite](https://vite.dev/) · [Three.js](https://threejs.org/) · [React Native](https://reactnative.dev/) · [Expo](https://expo.dev/) · [JetBrains Rider](https://www.jetbrains.com/rider/) · [MySQL](https://www.mysql.com/) · [Docker](https://www.docker.com/) · [Nginx](https://nginx.org/) · [ActiveMQ](https://activemq.apache.org/)

**Software Documentation**

La documentación se redactó en formato **Markdown (.md)** dentro de los repositorios, siguiendo GitFlow. El informe del proyecto vive en su propio repositorio (`upc-pre-202610-1asi0728-9077-SmartStay-report`). Los endpoints de los microservicios se documentan con Swagger mediante las anotaciones `[SwaggerOperation]` y `[SwaggerResponse]`. Los diagramas de arquitectura se escriben en Structurizr DSL, PlantUML y DBML. Cada cliente documenta su ejecución en el `README.md` de su repositorio.

**Software Testing**

El cliente web usa el runner incluido en [Node.js](https://nodejs.org/). Las pruebas de backend se ejecutan con el SDK de [.NET](https://dotnet.microsoft.com/download), y la prueba de humo se dirige al gateway de un entorno de demostración. Las comprobaciones de navegación se realizan en el navegador, registrando la vista, el rol y el resultado observado.

**Software Deployment**

El cliente web usa el runner incluido en Node.js (`npm test`). Las pruebas de backend se ejecutan con el SDK de .NET y la prueba de humo se dirige al gateway de un entorno de demostración. La aplicación móvil dispone de la verificación de tipos de TypeScript (`npm run typecheck`) y se valida de forma manual en el emulador o en un dispositivo. Las comprobaciones de navegación de la web se realizan en el navegador, registrando la vista, el rol y el resultado observado.

**Software Deployment**

El backend se ejecuta con **Docker Compose** (detalle en 7.1.4). La web se compila a archivos estáticos con Vite. La aplicación móvil se ejecuta con **Expo** en un emulador de Android o en un dispositivo físico con Expo Go, y puede empaquetarse como APK con EAS Build.

---

### 7.1.2. Source Code Management.

**Repositorios del proyecto**

El proyecto está organizado en la **organización de GitHub `1ASI0728-9077-SmartStay-Movildev`**, donde cada módulo tiene su propio repositorio.

| Componente | Tecnología | Repositorio | Despliegue |
|---|---|---|---|
| Aplicación móvil (huésped) | React Native (Expo) y TypeScript | https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-movil | Expo Go / APK de pruebas con EAS Build |
| Backend (Web Services) | ASP.NET Core (.NET 9), microservicios | https://github.com/1ASI0728-9077-SmartStay-Movildev/backend | Docker Compose |
| Aplicación web | Vue 3 y Vite | https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web | Compilación estática en `dist/` |
| Reporte | Markdown | https://github.com/1ASI0728-9077-SmartStay-Movildev/upc-pre-202610-1asi0728-9077-SmartStay-report | GitHub |
| Aplicación móvil | Kotlin (Android nativo) | https://github.com/Movil-dev-Aplicaciones-Moviles/smartstay-application-mobile | Android Studio Emulator / APK de pruebas |
| Aplicación web | Vue 3 y Vite | ZIP `frontend-web-main.zip`. URL del repositorio por confirmar con el equipo. | Vite local y compilación estática en `dist/` |
| Backend (Web Services) | ASP.NET Core (.NET 9), microservicios | https://github.com/Movil-dev-Aplicaciones-Moviles/application-mobile-backend | Docker Compose |
| Landing Page | HTML, CSS, JavaScript | https://github.com/Movil-dev-Aplicaciones-Moviles/landing-page | GitHub Actions / GitHub Pages |

El informe documenta **GitFlow** como modelo de trabajo del equipo. Para la entrega se deben vincular los commits, ramas y Pull Requests del frontend desde su repositorio. Los ZIP no incluyen historial Git.

**Estructura de la aplicación web**

`src/` agrupa el código por dominio, entre ellos IAM, Accommodations, Bookings, Payments, Profiles, Analytics y Concierge. El código común reside en `src/shared/` y `src/router.js` centraliza rutas y control de acceso. `package.json` define los scripts y `tests/integration.test.js` reúne las pruebas disponibles. El archivo `package-lock.json` mencionado en el README no figura en el ZIP recibido. Conviene recuperarlo desde el repositorio antes de usar `npm ci`.
| Backend (Web Services) | ASP.NET Core (.NET 9), microservicios | https://github.com/Movil-dev-Aplicaciones-Moviles/application-mobile-backend | Docker Compose |
| Landing Page | HTML, CSS, JavaScript | https://github.com/Movil-dev-Aplicaciones-Moviles/landing-page | GitHub Actions / GitHub Pages |

Todos los repositorios siguen el modelo **GitFlow**. La rama principal del repositorio móvil es `master`; en los demás es `main`.

**Estructura de la aplicación web**

`src/` agrupa el código por dominio, entre ellos IAM, Accommodations, Bookings, Payments, Profiles, Analytics y Concierge. El código común reside en `src/shared/` y `src/router.js` centraliza rutas y control de acceso. Los visores 3D y 360° están en `src/accommodations/presentation/`. `package.json` define los scripts y `tests/integration.test.js` reúne las pruebas. El repositorio no incluye `package-lock.json`, por lo que la instalación se hace con `npm install`.

**Estructura de la aplicación móvil**

```text
frontend-movil/
├── App.tsx                       # Navegación inferior (Habitaciones / Mis reservas)
├── app.json                      # Configuración de Expo (paquete pe.smartstay.mobile)
├── package.json                  # Dependencias y scripts (start, android, typecheck)
├── tsconfig.json                 # TypeScript en modo estricto
└── src/
    ├── api/                      # Cliente HTTP (client.ts) y tipos del backend (types.ts)
    ├── components/               # SceneViewer, PanoramaViewer y componentes de UI
    ├── screens/                  # Login, Rooms, RoomDetail, Explore y Bookings
    ├── state/                    # Sesión del usuario (session.tsx)
    └── viewer/                   # HTML de los visores Three.js que corren en la WebView
```

**Estructura del repositorio backend**

```text
backend/
├── compose.microservices.yml     # Orquestación de todos los contenedores
├── backend-aw-smartstay.sln      # Solución .NET
├── .env.example                  # Plantilla de variables (el .env real no se versiona)
├── .github/workflows/            # Construcción y publicación de imágenes Docker
├── contracts/                    # Contratos HTTP y constantes compartidas
├── src/Services/                 # Un proyecto por microservicio, cada uno con su Dockerfile
│   ├── SmartStay.IAM/
│   ├── SmartStay.Accommodations/
│   ├── SmartStay.Bookings/
│   ├── SmartStay.Payments/
│   ├── SmartStay.Profiles/
│   ├── SmartStay.Analytics/
│   └── SmartStay.Concierge/
├── tests/                        # Siete proyectos de pruebas unitarias (uno por servicio)
├── tools/                        # Migración (SmartStay.Database), seed, smoke y verificación de fronteras
├── deploy/nginx/nginx.conf       # Configuración del gateway
├── client-templates/             # Plantillas de clientes (vue-room-tour y android-nearby)
└── docs/                         # Documentación, ADR, migración y MVP
```

**Flujo de trabajo GitFlow**

El flujo se basa en el modelo "A Successful Git Branching Model", con ramas específicas para cada funcionalidad o corrección.

**Diagrama del flujo GitFlow:**

```text
main (producción)
 |
 |---- release/0.2.1
 |          |
develop    |
 |         |
 |---- feature/deployment
 |         |
 |         (desarrollo)
 |         |
 |<-------- (merge mediante Pull Request)
 |
 |---- feature/3D-view
 |         |
 |         (desarrollo)
 |         |
 |<-------- (merge mediante Pull Request)
 |
 |---- hotfix/<descripción>   (prevista para correcciones críticas)
 |         |
 |<-------- (merge a develop)
 |         |
main <---- (merge a main)
```

**Proceso de trabajo:**

1. **Nuevas funcionalidades:** se crea `feature/<nombre>` desde `develop`, se desarrolla y prueba, y se fusiona a `develop` mediante Pull Request. La rama se elimina tras integrarse.
2. **Preparación de versiones:** se crea `release/<versión>` desde `develop`, se hacen ajustes finales, se fusiona a `main`, se etiqueta la versión y se sincroniza de vuelta con `develop`.
3. **Correcciones críticas:** se crea `hotfix/<descripción>` desde `main`, se corrige, se fusiona a `main` y `develop` y se etiqueta la nueva versión. Hasta ahora no ha sido necesario usar esta rama.

**Estructura de ramas:**

- **`main`:** código estable y listo para entrega. Recibe los merges de `release/*` y los Pull Requests desde `develop`.
- **`develop`:** rama de integración donde se combinan y prueban las funcionalidades antes de pasar a `main`.
- **`feature/*`:** una rama por funcionalidad, por ejemplo `feature/deployment` y `feature/fix-docker` (backend), `feature/menu` (web), `feature/3D-view` (móvil) y `feature/development-evidence` o `feature/sprint-planning-1` (reporte).
- **`release/*`:** por ejemplo `release/0.2.1` (backend y web) y `release/2.1`, `release/2.2` y `release/2.3` (reporte).
- **`hotfix/*`:** prevista por el modelo; todavía sin uso.

**Evidencia de aplicación de GitFlow:**

- **Backend:** ramas `main` y `develop`; `feature/fix-docker` (PR #2) y `feature/deployment` (PR #3) integradas a `develop`; PR #4 de `develop` a `main`; `release/0.2.1`; tags `0.1.2` y `0.2.1`.
- **Aplicación web:** ramas `main` y `develop`; `feature/menu` integrada mediante el PR #1; `release/0.2.1` y tag `0.2.1`.
- **Aplicación móvil:** ramas `master` y `develop`; `feature/3D-view` integrada mediante el PR #1 y `develop` a `master` mediante el PR #2.
- **Reporte:** ramas `main` y `develop`; ramas `feature/*` por capítulo o evidencia y publicaciones `release/2.1`, `release/2.2` y `release/2.3`.

Para los mensajes de commit, el equipo aplica Conventional Commits con la forma `tipo(alcance): descripción`, usando los tipos `feat`, `fix`, `docs`, `refactor` y `chore`. Por ejemplo, `feat(payments): add payment processing components with api integration for booking payments.` y `fix(accommodations): corrige spawn de la escena VR`. Las versiones usan `MAJOR.MINOR.PATCH` conforme a versionado semántico y se publican como tags sin prefijo `v`.
Para los mensajes de commit, el equipo aplica Conventional Commits con la forma `tipo(alcance): descripción`. Por ejemplo, `docs(ux): documentar flujo de reservas` para documentación y `fix(bookings): mostrar estado de la reserva` para correcciones. Estos mensajes son ejemplos de la convención. Las versiones usan `vMAJOR.MINOR.PATCH` conforme a versionado semántico.

**Archivos excluidos del control de versiones**

**Archivos excluidos del control de versiones**

El archivo `.env` contiene la cadena de conexión a MySQL y otros secretos, por lo que está en `.gitignore` y se excluye de los contextos Docker (`.dockerignore`). En el repositorio solo existe `.env.example` como plantilla. Los secretos no se suben a Git ni se muestran en capturas del informe. En el cliente web, los archivos `.env.development` y `.env.production` contienen únicamente el origen público del gateway.
**Integración continua con GitHub Actions**

**Integración continua con GitHub Actions**

El workflow `Docker` (`.github/workflows/docker-publish.yml`) del backend construye y publica las imágenes de los microservicios:

| Aspecto | Configuración |
|---|---|
| Disparadores | `push` a `main`, tags `v*.*.*`, `pull_request` hacia `main` y ejecución diaria programada (`cron: 27 3 * * *`) |
| Estrategia | Matriz de 7 servicios en paralelo: Accommodations, Analytics, Bookings, Concierge, IAM, Payments y Profiles |
| Construcción | Docker Buildx con el `Dockerfile` de cada servicio (`src/Services/SmartStay.<Servicio>/Dockerfile`) y caché de GitHub Actions |
| Registro | GitHub Container Registry (`ghcr.io`), solo cuando el evento no es un Pull Request |
| Firma | Las imágenes publicadas se firman con cosign |

En un Pull Request el workflow solo comprueba que las imágenes compilen, sin publicarlas. Nginx y ActiveMQ usan imágenes públicas y `migrate` se construye localmente, por lo que no forman parte de la matriz. Las aplicaciones web y móvil no tienen workflow de CI en sus repositorios.

**Verificaciones de calidad**

**Pruebas del backend.** Cada microservicio tiene su propio proyecto de pruebas en `tests/`, con **xUnit**, **FluentAssertions** y **Moq**; los seis proyectos que necesitan persistencia usan el proveedor *EF Core InMemory* (Concierge no usa base de datos). Se ejecutan con `dotnet test backend-aw-smartstay.sln -c Release`.

| Proyecto de pruebas | Archivos de prueba | Pruebas | Alcance |
|---|---|---:|---|
| `SmartStay.Accommodations.Tests` | `AccommodationsDomainAndBoundaryTests.cs`, `MigrationDiscoveryTests.cs`, `RoomLayoutValidatorTests.cs`, `RoomVrSceneAssemblerTests.cs` | 18 | Dominio y fronteras del servicio, descubrimiento de migraciones, validación de la distribución de habitaciones y armado de la escena 3D/VR |
| `SmartStay.Analytics.Tests` | `AnalyticsProjectionTests.cs` | 2 | Proyecciones autónomas de métricas |
| `SmartStay.Bookings.Tests` | `BookingConcurrencyAndLockTests.cs`, `BookingLifecycleTests.cs` | 9 | Concurrencia y bloqueos por noche, y ciclo de vida de la reserva |
| `SmartStay.Concierge.Tests` | `ConciergeRecommendationTests.cs` | 5 | Recomendaciones del asistente con precios y presupuesto validados por el servidor |
| `SmartStay.IAM.Tests` | `IamSecurityAndTokenTests.cs` | 3 | Seguridad y emisión de tokens |
| `SmartStay.Payments.Tests` | `PaymentIdempotencyAndOutboxTests.cs` | 6 | Idempotencia de pagos y patrón outbox |
| `SmartStay.Profiles.Tests` | `ProfileCreationAndIsolationTests.cs` | 3 | Creación de perfiles y aislamiento entre usuarios |
| **Total** | 11 archivos | **46** | |

**Pruebas de los clientes.** El cliente web ejecuta `npm test` (13 pruebas con el runner nativo de Node: sesión y JWT, fechas y límites de estadía, permisos, normalización de errores, cabeceras y clave de idempotencia, y ausencia de reintentos automáticos) y `npm run build`, que compila correctamente con un aviso por el tamaño del bundle principal. La aplicación móvil ejecuta `npm run typecheck` (`tsc --noEmit`).

**Otras verificaciones del backend.** `tools/check-boundaries.sh` comprueba que ningún servicio referencie a otro y `tools/smoke-mvp.sh` es la prueba de humo de 13 pasos descrita en 7.1.4. El despliegue y las operaciones de negocio con servicios reales requieren evidencia independiente. No se encontraron archivos de prueba `.feature` en los repositorios.
**Verificaciones de calidad**

Las pruebas del cliente se ejecutan con el runner nativo de Node. En la revisión de este ZIP se ejecutaron `npm test` (13 pruebas aprobadas) y `npm run build` (compilación correcta, con aviso de tamaño de algunos bloques JavaScript). Las pruebas de contrato y los recorridos con respuestas simuladas se registran como evidencia de esos entornos. El despliegue y las operaciones de negocio con servicios reales requieren evidencia independiente.

El backend entregado incluye proyectos de pruebas .NET y un script de humo. El enunciado solicita también archivos de prueba `.feature` para Web Services. Esos archivos no se encontraron en el ZIP revisado y se deben recuperar o incorporar desde el repositorio correspondiente.


```bash
dotnet test backend-aw-smartstay.sln -c Release   # Pruebas unitarias del backend
bash tools/check-boundaries.sh                    # Verifica que ningún microservicio viole las fronteras arquitectónicas
bash tools/smoke-mvp.sh                           # Prueba de humo end-to-end de 13 pasos
npm test                                          # Pruebas del cliente web (en frontend-web)
npm run typecheck                                 # Verificación de tipos (en frontend-movil)
```

---

### 7.1.3. Source Code Style Guide & Conventions.

El equipo adopta convenciones de nomenclatura y guías de estilo estandarizadas para mantener la coherencia, legibilidad y escalabilidad del código. Variables, funciones, clases y archivos se nombran en **inglés**, según las convenciones de cada lenguaje.

**Kotlin (Android Studio)**

Referencias: [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html) y [Android Kotlin Style Guide](https://developer.android.com/kotlin/style-guide).

- **PascalCase** para clases y actividades (`LoginActivity`, `RoomManagementActivity`).
- **camelCase** para variables, funciones y parámetros (`guestName`, `validateLogin()`).
- Organización modular por paquetes (`activities`, `services`, `models`, `adapters`).
- Nombres descriptivos y consistentes para layouts XML y recursos visuales.

Componentes utilizados: `Activity`, `Fragment`, `RecyclerView`, `Intent`, `ViewModel`, Firebase y layouts XML.

**C# y ASP.NET Core (backend)**

Referencias: [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) y [ASP.NET Core fundamentals](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/).

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases, interfaces (prefijo `I`), métodos públicos | PascalCase | `RoomsController`, `IRoomQueryService` |
| Variables locales y parámetros | camelCase | `roomId`, `hotelQueryService` |
| Namespaces | `SmartStay.<Servicio>.<Capa>` | `SmartStay.Accommodations.Interfaces.REST` |
| Controladores | Sufijo `Controller` y ruta `api/v1/[controller]` | `HotelsController` → `/api/v1/hotels` |
| DTOs | `record` con sufijo `Resource` | `CreateHotelResource`, `HotelResource` |
| Comandos y consultas | Prefijo de intención | `CreateHotelCommand`, `GetHotelByIdQuery` |
| Conversión entre capas | Clases `...Assembler` | `HotelResourceFromEntityAssembler` |

Cada servicio se organiza por capas (`Domain`, `Application`, `Infrastructure` e `Interfaces`). Los controladores solo traducen HTTP a comandos y consultas, sin reglas de negocio. Cada endpoint declara su autorización por rol (`UserRoles.Guest`, `UserRoles.Admin`, `UserRoles.ChainAdmin`) y se documenta con Swagger.

**Reglas de arquitectura:**

- Cada servicio tiene su propio `DbContext` y sus propias tablas; ninguno accede al `DbContext` de otro.
- Los servicios se comunican por HTTP con contratos (`contracts/`) o por eventos en ActiveMQ.
- El código compartido se limita a contratos y constantes, nunca entidades ni repositorios.
- Los importes usan `decimal` y los precios los calcula el servidor, nunca el cliente.
- Las consultas SQL usan parámetros, sin concatenación de cadenas.
- El script `tools/check-boundaries.sh` verifica estas fronteras automáticamente.

**JavaScript y Vue (aplicación web)**

La aplicación web utiliza componentes de archivo único `.vue`, con `<script setup>` en las vistas revisadas. Los nombres de archivo usan minúsculas y guiones, como `booking-form.vue`. Las funciones y variables se nombran en camelCase. La presentación, las reglas del dominio y el acceso HTTP se ubican en carpetas diferenciadas (`presentation`, `domain`, `infrastructure` y `application`). Los textos de interfaz se centralizan en `src/locales/es.json` y `src/locales/en.json`. La comprobación disponible se ejecuta con `npm test` y `npm run build`.

**TypeScript y React Native (aplicación móvil)**

Referencias: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) y [React Native](https://reactnative.dev/docs/getting-started).

- **PascalCase** para componentes y pantallas, y para los archivos que los contienen (`RoomsScreen.tsx`, `SceneViewer.tsx`).
- **camelCase** para variables, funciones y parámetros; los tipos (`Room`, `Booking`, `RoomScene`) usan PascalCase.
- Componentes funcionales con hooks; la sesión del usuario se comparte mediante un contexto (`state/session.tsx`).
- Organización por carpetas de responsabilidad: `api`, `components`, `screens`, `state` y `viewer`.
- TypeScript en modo estricto (`"strict": true`), verificado con `npm run typecheck`.
**JavaScript y Vue**

La aplicación web utiliza componentes de archivo único `.vue`, con `<script setup>` en las vistas revisadas. Los nombres de archivo usan minúsculas y guiones, como `booking-form.vue`. Las funciones y variables se nombran en camelCase. La presentación, las reglas del dominio y el acceso HTTP se ubican en carpetas diferenciadas. Los textos de interfaz se centralizan en `src/locales/es.json` y `src/locales/en.json`. La comprobación disponible se ejecuta con `npm test` y `npm run build`.

**Buenas prácticas comunes**

- Nomenclatura en inglés.
- Principio **DRY** (*Don't Repeat Yourself*): evitar duplicación de código.
- Principio **KISS** (*Keep It Simple, Stupid*): priorizar soluciones simples y claras.
- Código con convenciones homogéneas entre los clientes y el backend; toda la información de negocio proviene del backend.
- Commits con Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `chore`) y revisión de código mediante Pull Request.

---

### 7.1.4. Software Deployment Configuration.

El despliegue considera los aspectos que garantizan la disponibilidad y correcta operación de los componentes del sistema.

**Backend (Web Services)**

El backend se ejecuta con **Docker Compose** a partir del archivo `compose.microservices.yml`. Solo la base de datos MySQL está alojada de forma remota (filess.io); los demás componentes corren como contenedores.

```text
Clientes (app móvil React Native, web Vue)
        │
        ▼
Nginx Gateway (puerto 8080)  ← único puerto publicado
        │
        ├── /api/v1/authentication, /api/v1/users     → IAM
        ├── /api/v1/rooms, /api/v1/hotels, /tours     → Accommodations
        ├── /api/v1/bookings                          → Bookings
        ├── /api/v1/payments                          → Payments
        ├── /api/v1/profiles                          → Profiles
        ├── /api/v1/analytics                         → Analytics
        └── /api/v1/concierge                         → Concierge ──▶ API de DeepSeek

Bookings, Payments y Analytics  ⇄  ActiveMQ
Servicios con persistencia      ⇄  MySQL (filess.io)
```

**Contenedores definidos:**

| Servicio | Imagen o construcción | Función |
|---|---|---|
| `migrate` | `tools/SmartStay.Database/Dockerfile` | Crea o actualiza los esquemas y siembra datos; termina al finalizar |
| `activemq` | `apache/activemq-classic:5.18.3` | Broker de mensajería (puertos 61616 y 8161) con volumen persistente `activemq_data` |
| `gateway` | `nginx:1.25-alpine` | Punto de entrada único; monta `deploy/nginx/nginx.conf` |
| `iam`, `accommodations`, `bookings`, `payments`, `profiles`, `analytics`, `concierge` | `src/Services/SmartStay.<Servicio>/Dockerfile` | Microservicios .NET 9 en el puerto interno 8080 |

Los microservicios usan `expose` (accesibles solo dentro de la red de Docker); únicamente el gateway publica un puerto (`GATEWAY_PORT`, por defecto 8080) y ActiveMQ publica sus puertos 61616 y 8161 para el entorno local. ActiveMQ y los siete microservicios tienen `healthcheck`. Los servicios esperan a que `migrate` termine correctamente; Bookings, Payments y Analytics esperan además a que ActiveMQ esté saludable, y el gateway arranca al final, cuando los siete servicios han iniciado. Concierge no usa base de datos.

**Variables de configuración (`.env`):**

| Variable | Obligatoria | Descripción |
|---|---|---|
| `MYSQL_CONNECTION_STRING` | Sí | Cadena de conexión a filess.io (conservar `SslMode=Required;Pooling=false;`) |
| `JWT_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`, `JWT_EXPIRATION_HOURS` | No | Tienen valor por defecto; el secreto debe cambiarse fuera de la demostración |
| `ACTIVEMQ_USER`, `ACTIVEMQ_PASSWORD`, `ACTIVEMQ_OPENWIRE_PORT`, `ACTIVEMQ_WEB_PORT` | No | Credenciales y puertos del broker |
| `GATEWAY_PORT` | No | Puerto del gateway (por defecto 8080) |
| `DEEPSEEK_API_KEY`, `DEEPSEEK_MODEL` | No | Clave y modelo de DeepSeek (por defecto `deepseek-chat`); sin clave, Concierge responde con un respaldo |

En una instalación nueva se copia `.env.example` a `.env` y se completa la cadena de conexión.

**Requisitos previos:** Docker Desktop con contenedores Linux y Docker Compose v2, una base MySQL en filess.io y conexión a Internet.

**Instalación inicial (base nueva):**

```powershell
docker compose -f compose.microservices.yml config --quiet
docker compose -f compose.microservices.yml build migrate
docker compose -f compose.microservices.yml run --rm migrate check
docker compose -f compose.microservices.yml run --rm migrate migrate
docker compose -f compose.microservices.yml run --rm migrate seed
docker compose -f compose.microservices.yml up --build -d
docker compose -f compose.microservices.yml restart gateway
docker compose -f compose.microservices.yml ps
```

Las migraciones se ejecutan una por servicio y de forma secuencial, nunca en paralelo. El comando `seed` agrega usuarios y datos de demostración sin borrar datos existentes; conviene ejecutarlo en una base destinada a la demo. El backend incluye la migración `20261109000000_AddRoomLayout` de Accommodations, que persiste la distribución de las habitaciones para el visor 3D.
Las migraciones se ejecutan una por servicio y de forma secuencial, nunca en paralelo. El comando `seed` prepara datos de demostración. Ejecutarlo en una base destinada a la demo y registrar la revisión del repositorio utilizada. El backend incluye la migración `20261109000000_AddRoomLayout` de Accommodations.
Las migraciones se ejecutan una por servicio y de forma secuencial, nunca en paralelo. El comando `seed` agrega usuarios de demostración sin borrar datos existentes.

**Arranque diario** (imágenes ya construidas y base inicializada):

```powershell
docker compose -f compose.microservices.yml up -d --no-deps --no-build --wait activemq iam accommodations bookings payments profiles analytics concierge
docker compose -f compose.microservices.yml up -d --no-deps --no-build gateway
docker compose -f compose.microservices.yml restart gateway
```

Se reinicia el gateway porque Nginx guarda en memoria las direcciones internas de los servicios, que cambian al recrear contenedores.

**Verificación y apagado:**

```powershell
Invoke-RestMethod 'http://localhost:8080/health'
Invoke-RestMethod 'http://localhost:8080/api/v1/rooms/search?district=Lima&guests=2'
docker compose -f compose.microservices.yml stop
```

Al detener los contenedores se conservan el volumen de ActiveMQ y los datos remotos de MySQL.

**Exposición pública para demostraciones.** Para que las aplicaciones cliente en otras redes accedan al backend se usa un túnel **Cloudflare Quick Tunnel** que apunta únicamente al gateway:

```powershell
& 'C:\Program Files (x86)\cloudflared\cloudflared.exe' tunnel --url http://localhost:8080
```

La dirección `https://<nombre-aleatorio>.trycloudflare.com` cambia en cada ejecución, por lo que se actualiza la URL base de las aplicaciones cliente. Nunca se exponen MySQL, ActiveMQ ni las APIs individuales.

**Validación del despliegue.** La prueba `bash tools/smoke-mvp.sh` ejecuta 13 pasos sobre el gateway:

| Paso | Verificación |
|---|---|
| 1 | Salud del API Gateway (`/health`) |
| 2 | Autenticación de `guest1`, `guest2` y de los administradores de ambos hoteles |
| 3 | Búsqueda en el catálogo de habitaciones |
| 4 | Manifiesto del Recorrido 360° (`/rooms/102/tour`) |
| 5 | Imagen panorámica del recorrido (`/tours/room-102/entry.jpg`) |
| 6 | Concierge con presupuesto suficiente: devuelve ofertas verificadas |
| 7 | Concierge con presupuesto excedido: no inventa habitaciones |
| 8 | Creación de una reserva de `guest1` en la habitación 102 |
| 9 | Consulta de las reservas propias (`/bookings/mine`) |
| 10 | Aislamiento: `guest2` no puede leer la reserva de `guest1` (HTTP 403) |
| 11 | Aislamiento: `guest2` no puede cancelar la reserva de `guest1` (HTTP 403) |
| 12 | Alcance por hotel: el administrador de Cusco no accede a la reserva de Grand Hotel Bolivar (HTTP 403) |
| 13 | Cancelación por el huésped propietario, con liberación del inventario |

| Usuario de prueba | Rol | Ámbito |
|---|---|---|
| `admin` | `admin` | Grand Hotel Bolivar (Lima) |
| `admin_cusco` | `admin` | Cusco Andean Lodge |
| `chain_admin` | `chain_admin` | Toda la cadena |
| `guest1`, `guest2` | `guest` | Huéspedes |

Las contraseñas de demostración se entregan fuera del informe.

**Web Application Deployment**

El cliente se prepara en un entorno Node compatible con el proyecto (Node 22.12+ o 20.19+) y se conecta al gateway mediante `VITE_MOVILDEV_API_URL`. El valor es el origen HTTP o HTTPS, sin el sufijo `/api/v1`, que el cliente añade. Los archivos de entorno de Vite contienen configuración pública y se incorporan al build. Las claves de DeepSeek y las credenciales de infraestructura corresponden al backend.

1. En la raíz del frontend, instalar dependencias con `npm install`.
2. Configurar el origen del gateway en `.env.development.local` y ejecutar `npm run dev`. Para una prueba local, usar `http://localhost:8080` si coincide con el puerto del gateway.
3. Ejecutar `npm test` y `npm run build`. Configurar el origen de producción antes de compilar.
4. Publicar el contenido de `dist/` en un alojamiento estático y configurar el retorno de `index.html` para las rutas de Vue Router, como `/catalog`. Si la web se sirve por HTTPS, usar también un gateway HTTPS.
5. Verificar el catálogo y las rutas privadas desde el origen publicado. Mientras se use el túnel temporal, mantener el gateway activo y reconstruir el frontend cuando cambie la URL.

El README del frontend registra pruebas unitarias y compilación, consultas públicas al gateway real y flujos de navegador con respuestas simuladas. El repositorio no incluye un workflow de publicación, por lo que el enlace de despliegue web definitivo queda por confirmar. La versión `0.2.1` está etiquetada en el repositorio.

**Mobile Application Deployment**

La aplicación móvil del huésped está desarrollada con **React Native y Expo** (TypeScript) en el repositorio `frontend-movil`. Consume la API a través del gateway y no guarda datos en el dispositivo: el token y la URL del servidor viven solo en memoria.

1. **Preparación del entorno:** instalar Node.js y ejecutar `npm install` y `npx expo install --fix`. Para probar en un emulador se usa un emulador de Android; para un dispositivo físico, la aplicación Expo Go.
2. **Ejecución:** `npx expo start`. La URL del backend se define de tres formas:
   - **Emulador Android:** la URL por defecto `http://10.0.2.2:8080` apunta al gateway de la PC anfitriona.
   - **Dispositivo con Expo Go (misma red WiFi):** en la pantalla de acceso, campo *Servidor*, se escribe `http://IP_DE_LA_PC:8080`.
   - **Túnel de demostración:** se escribe la URL `https` del túnel de Cloudflare en el mismo campo. La URL inicial también puede fijarse con la variable `EXPO_PUBLIC_API_URL`.
3. **APK de pruebas:** se genera con EAS Build (`npm i -g eas-cli` y `eas build -p android --profile preview`). El repositorio no incluye `eas.json`, por lo que el perfil `preview` debe configurarse antes del primer empaquetado.
4. **Configuración de red:** `app.json` habilita tráfico HTTP plano con `expo-build-properties` solo para pruebas locales; con un gateway público debe usarse HTTPS. El paquete Android es `pe.smartstay.mobile`.
5. **Servicios integrados:** consumo de las APIs REST del gateway: autenticación (`/api/v1/authentication/sign-in`), búsqueda de habitaciones (`/api/v1/rooms/search`), escena 3D (`/api/v1/rooms/{id}/vr`), recorrido 360° (`/api/v1/rooms/{id}/tour`) y reservas (`/api/v1/bookings`).

**Funcionalidades validadas en la aplicación del huésped.** La aplicación se valida con el usuario de prueba `guest1` y ofrece dos secciones en la navegación inferior: *Habitaciones* y *Mis reservas* (con cancelación). Al abrir una habitación, el botón *Explorar en 3D / 360°* muestra, por ejemplo, *Cusco Andean Lodge · #201* o *Grand Hotel Bolivar · #101* con dos modos:

- **Habitación 3D:** visor interactivo Three.js dentro de una `WebView` que representa de forma esquemática las paredes, el piso y las camas a partir de la distribución de la habitación. Muestra la superficie, el largo × ancho y la altura (42 m², 6 × 7 m y 3 m en la #201; 10.5 m², 3 × 3.5 m y 2.6 m en la #101).
- **Controles del visor:** el huésped arrastra para rotar y pellizca con dos dedos para acercar o desplazar. La casilla *Ver paredes* muestra u oculta las paredes y el botón *Restablecer vista* devuelve la cámara a su posición inicial.
- **Recorrido 360°:** visor panorámico de los nodos del recorrido, con controles de acercar, alejar y restablecer.
- **Paneles informativos:** área, tipo de piso (por ejemplo, *Porcelain* o *Wood*), camas (por ejemplo, *King, 1 plaza*) y capacidad en huéspedes, entregados por el backend junto con la escena.

Las reservas creadas desde la aplicación móvil quedan en estado `PendingPayment`, porque la aplicación no incluye el módulo de pago; la confirmación o expiración se gestiona desde el backend o la web.
El cliente se prepara en un entorno Node compatible con el proyecto y se conecta al gateway mediante `VITE_MOVILDEV_API_URL`. El valor es el origen HTTP o HTTPS, sin el sufijo `/api/v1`, que el cliente añade. Los archivos de entorno de Vite contienen configuración pública y se incorporan al build. Las claves de DeepSeek y las credenciales de infraestructura corresponden al backend.

1. En la raíz del frontend, instalar dependencias con `npm install`, o con `npm ci` si se recupera el lockfile del repositorio.
2. Configurar el origen del gateway en `.env.development.local` y ejecutar `npm run dev`. Para una prueba local, usar `http://localhost:8080` si coincide con el puerto del gateway.
3. Ejecutar `npm test` y `npm run build`. Configurar el origen de producción antes de compilar.
4. Publicar el contenido de `dist/` en un alojamiento estático y configurar el retorno de `index.html` para las rutas de Vue Router, como `/catalog`. Si la web se sirve por HTTPS, usar también un gateway HTTPS.
5. Verificar el catálogo y las rutas privadas desde el origen publicado. Si se utiliza el túnel temporal, mantener el gateway activo y reconstruir el frontend cuando cambie la URL.

El README del frontend registra pruebas unitarias y compilación, consultas públicas al gateway real y flujos de navegador con respuestas simuladas. La prueba con cuentas reales de demostración y el enlace de despliegue web definitivo quedan por confirmar. El ZIP web no incluye un workflow de publicación.

**Mobile Application Deployment**

![Habitación 3D - Cusco Andean Lodge #201](assets/images/cap7/mobile-room-3d-cusco-201.png)

*Visor de Habitación 3D de la habitación #201 del Cusco Andean Lodge (42 m²), con las paredes visibles, una cama King y dos camas de 1 plaza.*

![Habitación 3D - Grand Hotel Bolivar #101](assets/images/cap7/mobile-room-3d-bolivar-101.png)
**Evidencia por incorporar:** captura de la app móvil en el emulador o un dispositivo de prueba.
![Android Studio Emulator](assets/Chapter-IIII//android-studio-emulator.jpg)

*Visor de Habitación 3D de la habitación #101 del Grand Hotel Bolivar (10.5 m²), con una cama de 1 plaza y piso de madera.*

**Landing Page**

La Landing Page se despliega con **GitHub Actions** en GitHub Pages: https://movil-dev-aplicaciones-moviles.github.io/landing-page/. Su repositorio permanece en la organización anterior del equipo.

**Integración y despliegue continuo (CI/CD)**

- Todos los repositorios están conectados a **GitHub** (organización `1ASI0728-9077-SmartStay-Movildev`) y siguen GitFlow.
- En el backend, GitHub Actions construye las imágenes de los siete microservicios y las publica en `ghcr.io` al integrar en `main`. La publicación por tags aplica a los tags con el formato `v*.*.*`.
- En la Landing Page, GitHub Actions publica el sitio al fusionar en `main`.
- La aplicación web se compila con `npm run build` y la aplicación móvil se prueba con Expo y se empaqueta con EAS Build; ninguno de los dos tiene todavía un workflow de CI/CD.

**Limitaciones conocidas**

- IoT para domótica está definido como diseño en el capítulo IV. La integración con un gateway IoT y la prueba de comandos y telemetría quedan pendientes en la versión entregada. ActiveMQ documenta mensajería entre servicios.
- El código entregado no aporta evidencia de un componente Web3 desplegado. Los visores disponibles son una experiencia 3D/360° en la web y en la aplicación móvil.
- La aplicación móvil implementada es la del huésped: login, búsqueda, reservas y visores 3D/360°. La aplicación del staff, las notificaciones push (Firebase), los pagos y Concierge en móvil figuran en el diseño, pero no están en el código entregado. La plantilla Android de compartición Nearby está en `client-templates/android-nearby` del backend.
- El visor móvil carga Three.js desde un CDN, por lo que requiere conexión a Internet. La vista 3D es una representación esquemática basada en las dimensiones y la distribución de la habitación, no un modelo fotorrealista.
- Los tags publicados (`0.1.2` y `0.2.1`) no llevan el prefijo `v`, así que no activan el disparador `v*.*.*` del workflow; las imágenes se publican al integrar en `main`.
- La base MySQL gratuita de filess.io tiene límites de espacio y conexiones, por lo que se usan pocos datos, una instancia por API y `Pooling=false`.
- Una sola base y credenciales compartidas son una simplificación académica; en producción cada servicio tendría su propia base.
- El túnel de Cloudflare es temporal y adecuado para demostraciones, no para producción.

### 7.2.1. Sprint 1

#### 7.2.1.1. Sprint Planning 1.

A través de una reunión en la plataforma Discord, se planteó el inicio del Sprint 1. Durante la sesión se discutieron los objetivos principales, el cronograma de trabajo y la distribución de tareas para el desarrollo de la presencia digital de la startup.

| Sprint #                         | Sprint 1                                                                                                                                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background**   |                                                                                                                                                                                                   |
| Date                             | 2026-10-19                                                                                                                                                                                        |
| Time                             | 09:30 pm (GMT-5)                                                                                                                                                                                  |
| Location                         | Modalidad remota mediante la plataforma Discord                                                                                                                                                   |
| Prepared By                      | Howard Robles, Guillermo Arturo                                                                                                                                                                   |
| Attendees (to planning meeting)  | Arévalo Meza, John Telesforo <br /> Howard Robles, Guillermo Arturo <br /> Santur Tello, Andrea Elizabeth <br /> Verona Flores, Ítalo Sebastián <br />|
| Sprint n-1 Review Summary        | No hubo sprint anterior                                                                                                                                                                           |
| Sprint n-1 Retrospective Summary | No hubo sprint anterior                                                                                                                                                                           |
| **Sprint Goal & User Stories**   |                                                                                                                                                                                                   |
| Sprint 1 Goal                    | Entregar una primera versión de la landing page de SmartStay para que los administradores de hoteles y los huéspedes puedan conocer los beneficios de la plataforma según su perfil, consultar casos de éxito e información de la empresa, y solicitar una demostración o contactar al equipo comercial.                                                                                                                                                                                                 |
| Sprint 1 Velocity                | 15                                                                                                                                                                                                  |
| Sum of Story Points              | 15                                                                                                                                                                                                 |

#### 7.2.1.2. Sprint Backlog 1.

| ID | Historia de usuario | Story Points |
|---|---|---:|
| US-24 | Como visitante, quiero encontrar información según mi perfil de administrador de hotel o huésped para entender los beneficios de SmartStay. | 5 |
| US-26 | Como visitante interesado, quiero consultar casos de éxito y testimonios de hoteles para evaluar cómo SmartStay puede aportar a la operación hotelera. | 5 |
| US-27 | Como visitante interesado, quiero solicitar una demostración y contactar al equipo comercial para conocer mejor la plataforma. | 3 |
| US-28 | Como visitante, quiero conocer la misión, la visión y los valores de SmartStay para entender la filosofía de la empresa. | 2 |
| | **Sum of Story Points** | **15** |


| Work-item / Task | Description | Estimation (hours) |
|---|---|---:|
| US24-01 | Definir los beneficios y las llamadas a la acción para administradores de hoteles y huéspedes. | 2 |
| US24-02 | Implementar la navegación y las secciones de beneficios por perfil en la landing page. | 3 |
| US24-03 | Verificar en escritorio y móvil que ambos perfiles encuentren su sección en menos de tres clics. | 2 |
| US26-01 | Seleccionar y redactar los casos de éxito y testimonios con contenido validado por el equipo. | 2 |
| US26-02 | Implementar la sección de casos de éxito y testimonios con tarjetas adaptables. | 2 |
| US26-03 | Verificar que las tarjetas se lean correctamente en escritorio y móvil. | 1 |
| US27-01 | Implementar el botón «Solicitar demo» y el formulario de contacto comercial. | 2 |
| US27-02 | Validar los campos obligatorios y mostrar mensajes de confirmación y error. | 2 |
| US27-03 | Probar el envío al canal comercial configurado y comprobar la respuesta al visitante. | 1 |
| US28-01 | Redactar el contenido de misión, visión y valores. | 1 |
| US28-02 | Implementar la sección «Sobre nosotros» y enlazarla desde la navegación o el pie de página. | 1 |
| US28-03 | Verificar que el enlace funcione y que el contenido sea legible en móvil. | 1 |
| | **Total de horas estimadas** | **20** |

#### 7.2.1.3. Development Evidence for Sprint Review.

***Backend***

Cambios en los microservicios, la base de datos, el entorno Docker y las integraciones del backend.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| backend | main | [`67323de`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/67323dec1766d0fb8e46b6579f72571d4d0a9349) | Merge branch 'release/0.2.1' into main | Integración de la rama de publicación `release/0.2.1` en `main`. | 11/11/2026 |
| backend | main | [`e308b39`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/e308b39f2bed003bef0042c54aa255c1351f6a11) | feat(sln): add new project for smartstay.database and configure build settings. | Incorporación de `SmartStay.Database` a la solución y configuración de su compilación. | 11/11/2026 |
| backend | main | [`1b7e2d5`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/1b7e2d534137ad316b46d15659d0facbd64bb4a3) | feat(database): add separate inbox tables for bookings, payments, and analytics. | Creación de tablas inbox separadas para Bookings, Payments y Analytics. | 11/11/2026 |
| backend | main | [`dd188e5`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/dd188e5875102dc1f1990efa05bf392d9e3354e5) | Merge pull request #4 from 1ASI0728-9077-SmartStay-Movildev/develop | Integración de los cambios de `develop` mediante el PR #4. | 11/11/2026 |
| backend | main | [`6d91c99`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/6d91c9988592b5df71f4022d2fb8e0e473d39f99) | Merge pull request #3 from 1ASI0728-9077-SmartStay-Movildev/feature/deployment | Integración de `feature/deployment` mediante el PR #3. | 11/11/2026 |
| backend | main | [`62da73b`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/62da73b23eb7e7d2b0219231a6563e89774df34b) | docs: update readme with demo setup instructions for smartstay and cloudflare tunnel installation. | Actualización del README con los pasos para preparar la demo e instalar Cloudflare Tunnel. | 11/11/2026 |
| backend | main | [`bee2f3f`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/bee2f3f57e22db1f1989a369e6d72c46bffe470b) | refactor(database): rename inbox message tables and update connection string handling for payments and accommodations. | Renombrado de tablas inbox y ajustes en las cadenas de conexión de Payments y Accommodations. | 11/11/2026 |
| backend | main | [`03b7933`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/03b7933f2d7177c2c6296437e08cb1407b6a7362) | refactor(config): clear connection strings in appsettings.json for security. | Retiro de las cadenas de conexión de `appsettings.json`. | 11/11/2026 |
| backend | main | [`0d50840`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/0d5084058712ccdf1025e737af093f9f68f12ef4) | refactor(database): update connection string handling and table naming conventions for accommodations and analytics. | Ajustes en el manejo de conexiones y en los nombres de tablas de Accommodations y Analytics. | 11/11/2026 |
| backend | main | [`cfb456a`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/cfb456af3e46e912fa172826f0a02faa26b7fd7e) | refactor(docker): update mysql service configuration and remove migration scripts. | Actualización de MySQL en Docker y retiro de scripts de migración. | 11/11/2026 |
| backend | main | [`c18f739`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/c18f739dd5f9f290436690f50a3fd6b413f5ef53) | Merge branch '3d-model' into develop | Integración de la rama `3d-model` en `develop`; el commit forma parte del historial de `main`. | 11/11/2026 |
| backend | main | [`6178666`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/6178666bc14699723ee3b671b3580194100df98d) | fix(accommodations): corrige spawn de la escena VR | Corrección del punto de aparición del usuario en la escena de realidad virtual. | 10/11/2026 |
| backend | main | [`41a52ac`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/41a52ac35c819baef904b0c9c40866927f8c4158) | feat: complete room layout validation and VR support | Finalización de la validación de la distribución de habitaciones y del soporte de realidad virtual. | 09/11/2026 |
| backend | main | [`7fd2b55`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/7fd2b557674ceb64ab3f0a643c91a2b5a3970b54) | feat(frontend): add Vue 3D room designer template | Incorporación de una plantilla Vue para diseñar habitaciones en 3D. | 08/11/2026 |
| backend | main | [`afd4cee`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/afd4cee4a532acacd885167252601c64e50d835b) | feat(api): expose room layout and VR endpoints | Exposición de endpoints para la distribución de habitaciones y las vistas de realidad virtual. | 08/11/2026 |
| backend | main | [`dbb0672`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/dbb0672dbfd0e5d9531eed93b3c97830ea91f155) | feat(accommodations): add layout validation and VR contracts | Incorporación de validaciones de la distribución y contratos para realidad virtual. | 08/11/2026 |
| backend | main | [`0e0dba8`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/0e0dba8dd953dbf201d6350229296435763185d9) | feat(accommodations): persist room layout metadata | Persistencia de los metadatos de la distribución de las habitaciones. | 08/11/2026 |
| backend | main | [`85cbcd7`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/85cbcd7ed905865f7e4abe85dc6e40796e53493e) | first commit | Actualización de una línea del README. | 04/11/2026 |
| backend | main | [`8aa142e`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/8aa142ef75897527a7960491e698b4d6281bbf10) | fix(infra): update docker healthchecks, fix publish --no-restore, BOM in SQL, and HTTP 403 authorization | Correcciones en los chequeos de salud de Docker, la publicación con `--no-restore`, el BOM de SQL y la autorización HTTP 403. | 02/11/2026 |
| backend | main | [`b09f0cb`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/b09f0cb2a4dcff0ce37298203f8230aff19fb717) | fix(security): resolve audit vulnerabilities in payments atomicity, IAM session revocation, tenant boundaries and secrets | Correcciones de auditoría en atomicidad de pagos, revocación de sesiones de IAM, aislamiento entre hoteles y manejo de secretos. | 02/11/2026 |
| backend | main | [`140e2ca`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/140e2ca941f645d9bc1f12719e14ca876841791c) | fix(mvp): close all feedback gaps in Concierge truth, Bookings concurrency and permissions, 360 tour, Nearby P2P and smoke E2E | Correcciones en Concierge, concurrencia y permisos de reservas, recorrido 360°, Nearby P2P y pruebas de extremo a extremo. | 27/10/2026 |
| backend | main | [`4f4249c`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/4f4249c10494453014f88a23d3a9e457b90541e5) | feat(mvp): complete Concierge microservice, 360 tour assets, Nearby Android templates and smoke verification | Finalización de Concierge, recursos para recorridos 360°, plantillas Nearby de Android y pruebas de humo. | 27/10/2026 |
| backend | main | [`9efb8f0`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/9efb8f0f5de4c13ebcc07e2518a0d60cbe0080e8) | feat(core): complete Phase 1 reliable core, room search, availability check, ownership enforcement and reservation expiration | Incorporación de búsqueda de habitaciones, consulta de disponibilidad, verificación de titularidad y vencimiento de reservas. | 27/10/2026 |
| backend | main | [`1bd34a1`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/1bd34a105cfa0b844a140aaca20b73f54a837901) | chore(mvp): complete Phase 0 baseline, cleanup manifest, domain tests porting and monolith retirement | Preparación de la base del MVP, limpieza del manifiesto, traslado de pruebas de dominio y retiro del monolito. | 27/10/2026 |
| backend | main | [`0d0883b`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/0d0883bd5040dec5ce50232872739bfdc18d8e2a) | feat(ops): complete Phase 9 monolith decommissioning, operations runbook, compose healthchecks and migrations automation | Retiro del monolito, guía de operaciones, chequeos de salud en Compose y automatización de migraciones. | 26/10/2026 |
| backend | main | [`7ddc1b4`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/7ddc1b48c6e323c28dd3463504086375709885ec) | feat(analytics): complete Phase 8 extraction of SmartStay.Analytics, autonomous projections, migrations and gateway routing | Separación de Analytics como microservicio con proyecciones autónomas, migraciones y rutas en el gateway. | 26/10/2026 |
| backend | main | [`346098b`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/346098bca604fd09b3c1d7fda86510eef12a157d) | feat(iam): complete Phase 7 extraction of SmartStay.IAM, internal token verification, tests and gateway routing | Separación de IAM como microservicio con verificación interna de tokens, pruebas y rutas en el gateway. | 26/10/2026 |
| backend | main | [`2c59b85`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/2c59b851659b76c72ce550d02fabb58de4e873d8) | feat(profiles): complete Phase 6 extraction of SmartStay.Profiles, migrations, tests and gateway routing | Separación de Profiles como microservicio con migraciones, pruebas y rutas en el gateway. | 26/10/2026 |
| backend | main | [`8dcd954`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/8dcd95471add5e557c822fdba45b4b4b1c89879a) | feat(payments): complete Phase 5 extraction of SmartStay.Payments, outbox/inbox messaging, idempotency, saga and gateway routing | Separación de Payments como microservicio con mensajería outbox/inbox, idempotencia, saga y rutas en el gateway. | 26/10/2026 |
| backend | main | [`e79f2bd`](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/e79f2bdb77eee7c8f98e398918b151724c8daee8) | feat(bookings): complete Phase 4 extraction of SmartStay.Bookings, physical night locks, tests and gateway routing | Separación de Bookings como microservicio con bloqueos por noche, pruebas y rutas en el gateway. | 26/10/2026 |

***Frontend web***

Integración de los módulos web con la API y publicación de la versión 0.2.1.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| frontend-web | main | [`8537005`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/8537005a6e0e865f2cb65ee252eb03d4dec4022b) | Merge branch 'release/0.2.1' into main | Integración de la rama de publicación `release/0.2.1` en `main`. | 11/11/2026 |
| frontend-web | main | [`a3799a9`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/a3799a996e4a1b4566f1e4953e9d279ef8701a96) | Merge pull request #1 from 1ASI0728-9077-SmartStay-Movildev/feature/menu | Integración de `feature/menu` mediante el PR #1. | 11/11/2026 |
| frontend-web | main | [`b245b7b`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/b245b7b35718563e26ec7b08e2e5c7dd805e31c4) | docs: update readme.md with project setup, functionality, and validation details. | Actualización del README con la configuración, las funcionalidades y los pasos de validación. | 11/11/2026 |
| frontend-web | main | [`5992fc3`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/5992fc3b60c513830351cc54261d1c58cbf24332) | feat(payments): add payment processing components with api integration for booking payments. | Incorporación de componentes e integración con la API para pagar reservas. | 11/11/2026 |
| frontend-web | main | [`38c8ce1`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/38c8ce1c46e2f699dc4e67915fdeb1ed03dc62b5) | feat(profiles): add profile management components with api integration for user profiles. | Incorporación de componentes e integración con la API para gestionar perfiles. | 11/11/2026 |
| frontend-web | main | [`251e43d`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/251e43d8d071b5ba6b3384a363b3ba1095053185) | feat(concierge): add chat functionality with request handling and api integration. | Incorporación del chat de Concierge y del manejo de solicitudes a la API. | 11/11/2026 |
| frontend-web | main | [`5e654e7`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/5e654e7b360950ebc0810291166443e2e9068c9e) | feat(bookings): add booking detail, form, and listings components with api integration. | Incorporación del detalle, formulario y listado de reservas con integración a la API. | 11/11/2026 |
| frontend-web | main | [`0ca9ba8`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/0ca9ba8c1fdf91568fdecaf36d763340fab64268) | feat(analytics): add analytics component and api integration for monthly performance metrics. | Incorporación de la vista de indicadores mensuales y su integración con la API. | 11/11/2026 |
| frontend-web | main | [`7e042d2`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/7e042d2db560389327736b1fe6a08c47099b7bec) | feat: implement error normalization and http client setup for api requests. | Configuración del cliente HTTP y normalización de errores en las solicitudes a la API. | 11/11/2026 |
| frontend-web | main | [`476ba08`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/476ba082cfc667c99a398986f90b6cf207ff720a) | feat(accommodations): add accommodations component and api integration for hotel and room listings. | Incorporación del listado de hoteles y habitaciones con integración a la API. | 11/11/2026 |

***Frontend móvil***

Implementación de la estructura inicial del MVP móvil y de las vistas 3D.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| frontend-movil | master | [`81a946c`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-movil/commit/81a946c72cde8ca4d548e27916dfa112b74ec778) | Merge pull request #2 from 1ASI0728-9077-SmartStay-Movildev/develop | Integración de `develop` en `master` mediante el PR #2. | 12/11/2026 |
| frontend-movil | master | [`1049dec`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-movil/commit/1049decac9b7326373479aa7d3354e0bcf65813f) | Merge pull request #1 from 1ASI0728-9077-SmartStay-Movildev/feature/3D-view | Integración de `feature/3D-view` mediante el PR #1. | 12/11/2026 |
| frontend-movil | master | [`0afd74b`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-movil/commit/0afd74baa96450133e8836381c162e7cb21f68c2) | feat: Add 3d views | Incorporación de las vistas 3D en la aplicación móvil. | 12/11/2026 |
| frontend-movil | master | [`b782fca`](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-movil/commit/b782fcafa661bff2f6d95281f3cac949d845c8c0) | feat: First structure & mvp | Implementación de la estructura inicial de la aplicación móvil y su MVP. | 12/11/2026 |

#### 7.2.1.4. Testing Suite Evidence for Sprint Review.

No se realizaron pruebas unitarias ni de integración durante este sprint, ya que el enfoque principal fue establecer la base del proyecto y garantizar la funcionalidad esencial de la landing page y los módulos de IAM y Suscriptions. Las pruebas se planificarán para los próximos sprints, una vez que se hayan consolidado las funcionalidades básicas y se cuente con un entorno más estable para realizar pruebas exhaustivas.

#### 7.2.1.5. Execution Evidence for Sprint Review.

A continuación, se muestra un video con los avances realizados durante el Sprint 1.

Video del sprint1:

<img src="assets/images/cap7/video-execution-1.png" alt="cap7" style="height: 500px !important; width: 700px !important;">

Enlace del video: [Video Sprint1](https://youtu.be/ByMxDpFIc1c)

Duración: 0:00 - 01:40

#### 7.2.1.6. Services Documentation Evidence for Sprint Review.

Durante el Sprint 1 se avanzó en el diseño de la landing page de SmartStay y se desarrollaron las primeras funcionalidades de la plataforma web y móvil.

- Se diseñó la landing page para presentar los beneficios de SmartStay a administradores de hoteles y huéspedes.
- Se integró el frontend web con la API para el inicio de sesión, la consulta del catálogo y la gestión de reservas.
- Se implementó la estructura inicial de la aplicación móvil y se incorporaron las vistas 3D.
- Se verificó el flujo de inicio de sesión, consulta del catálogo, creación, consulta y cancelación de una reserva.

#### 7.2.1.7. Software Deployment Evidence for Sprint Review.

El backend de SmartStay se preparó para la demo con Docker Compose. Los siete microservicios .NET, ActiveMQ y el gateway Nginx se ejecutan en una computadora del equipo. MySQL está alojado en filess.io, por lo que los datos se conservan al detener los contenedores.

- **Base de datos.** Se configuró una base MySQL compartida en filess.io y se aplicaron las migraciones. Los seis servicios que usan MySQL mantienen sus propias tablas e historial de migraciones. Concierge funciona sin base de datos. La conexión se configura con `MYSQL_CONNECTION_STRING` en un archivo `.env` local, excluido de Git.
- **Ejecución del backend.** Docker Compose levanta los servicios y Nginx reúne las rutas de la API en `http://localhost:8080`. Se verificaron el estado del gateway y el flujo de inicio de sesión, consulta del catálogo, creación, consulta y cancelación de una reserva.
- **Acceso para la demo.** Cloudflare Tunnel permite exponer el gateway mediante una URL HTTPS temporal. Esa dirección sirve como URL base para conectar el frontend. El acceso público depende de que la computadora, Docker y el túnel sigan activos.

Los pasos para iniciar el backend, comprobar `/health` y abrir el túnel quedaron documentados en el [README del backend](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/blob/67323de/README.md).

#### 7.2.1.8. Team Collaboration Insights during Sprint 1.

Se crearon ramas específicas para cada actions (feature/[actions-entite-command/query]), permitiendo un trabajo paralelo organizado.

Cada miembro del equipo asumió la responsabilidad de desarrollar una o más secciones del Landing page y app web. Se realizaron commits frecuentes, registrando avances de manera continua y detallada. Las funcionalidades desarrolladas se integraron mediante Pull Requests hacia la rama develop con ayuda de la herramienta GitFlowHelper. Se mantuvo una comunicación constante mediante la plataforma Discord para coordinar avances y resolver dudas en tiempo real. Se aplicaron buenas prácticas de programación, control de versiones y colaboración en equipo.

***Backend***

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap7/Analytics_Colaborations_Backend_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap7/Analytics_Commitss_Backend_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

***Frontend móvil***

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap7/Analytics_Colaborations_Front_Movil_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap7/Analytics_Commitss_Front_Movil_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

***Frontend web**

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap7/Analytics_Colaborations_Front_Web_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap7/Analytics_Commitss_Front_Web_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

### 7.2.1. Sprint 2

#### 7.2.1.1. Sprint Planning 2.

La planificación del Sprint 2 toma como base los avances del sprint anterior en la landing page, las aplicaciones web y móvil, y los servicios del backend. Se propone completar la integración de las funcionalidades principales y verificar su funcionamiento mediante pruebas del flujo de autenticación, consulta del catálogo y gestión de reservas.

| Sprint #                         | Sprint 1                                                                                                                                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background**   |                                                                                                                                                                                                   |
| Date                             | 2026-11-19                                                                                                                                                                                        |
| Time                             | 09:30 pm (GMT-5)                                                                                                                                                                                  |
| Location                         | Modalidad remota mediante la plataforma Discord                                                                                                                                                   |
| Prepared By                      | Howard Robles, Guillermo Arturo                                                                                                                                                                   |
| Attendees (to planning meeting)  | Arévalo Meza, John Telesforo <br /> Howard Robles, Guillermo Arturo <br /> Santur Tello, Andrea Elizabeth <br /> Verona Flores, Ítalo Sebastián <br />|
| Sprint n-1 Review Summary        | Durante el Sprint 1 se diseñó la landing page, se integraron funcionalidades del frontend web con la API y se implementaron la estructura inicial de la aplicación móvil y las vistas 3D. También se preparó el backend con Docker Compose, MySQL en filess.io y acceso temporal mediante Cloudflare Tunnel.                                                                                                                                                                           |
| Sprint n-1 Retrospective Summary | Para el cierre del proyecto se prioriza completar la integración, corregir errores y registrar evidencias de pruebas. Se requiere que las historias seleccionadas, los resultados demostrados y la documentación final sean consistentes.                                                                                                                                                                           |
| **Sprint Goal & User Stories**   |                                                                                                                                                                                                   |
| Sprint 2 Goal                    | Entregar la versión final de SmartStay con las funcionalidades comprometidas integradas en las aplicaciones web y móvil, verificadas mediante pruebas, y acompañadas de documentación y un entorno de demostración operativo para la presentación final.                                                                                                                                                                                                 |
| Sprint 2 Velocity                | 15                                                                                                                                                                                                  |
| Sum of Story Points              | 15                                                                                                                                                                                                 |

#### 7.2.1.2. Sprint Backlog 2.

| ID | Historia de usuario | Story Points |
|---|---|---:|
| US-01 | Como nuevo usuario, quiero registrarme en SmartStay validando mi correo electrónico para acceder a las funcionalidades según mi rol. | 3 |
| US-02 | Como usuario registrado, quiero iniciar sesión de forma segura para acceder a mi panel personalizado según mi rol. | 3 |
| US-05 | Como administrador, quiero un panel centralizado con información clave para gestionar mi hotel de forma eficiente. | 8 |
| US-06 | Como administrador, quiero gestionar todos los estados de las habitaciones para optimizar las operaciones diarias. | 5 |
| US-07 | Como administrador, quiero gestionar todas las reservas en un solo lugar para evitar el overbooking y optimizar la ocupación. | 8 |
| | **Sum of Story Points** | **27** |

| Work-item / Task | Description | Estimation (hours) |
|---|---|---:|
| US24-01 | Definir los beneficios y las llamadas a la acción para administradores de hoteles y huéspedes. | 2 |
| US24-02 | Implementar la navegación y las secciones de beneficios por perfil en la landing page. | 3 |
| US24-03 | Verificar en escritorio y móvil que ambos perfiles encuentren su sección en menos de tres clics. | 2 |
| US26-01 | Seleccionar y redactar los casos de éxito y testimonios con contenido validado por el equipo. | 2 |
| US26-02 | Implementar la sección de casos de éxito y testimonios con tarjetas adaptables. | 2 |
| US26-03 | Verificar que las tarjetas se lean correctamente en escritorio y móvil. | 1 |
| US27-01 | Implementar el botón «Solicitar demo» y el formulario de contacto comercial. | 2 |
| US27-02 | Validar los campos obligatorios y mostrar mensajes de confirmación y error. | 2 |
| US27-03 | Probar el envío al canal comercial configurado y comprobar la respuesta al visitante. | 1 |
| US28-01 | Redactar el contenido de misión, visión y valores. | 1 |
| US28-02 | Implementar la sección «Sobre nosotros» y enlazarla desde la navegación o el pie de página. | 1 |
| US28-03 | Verificar que el enlace funcione y que el contenido sea legible en móvil. | 1 |
| | **Total de horas estimadas** | **20** |

#### 7.2.2.3. Development Evidence for Sprint Review.

**Backend**

Se realizaron mejoras en reservas, pagos, Concierge y recorridos panorámicos. También se incorporaron pruebas de extremo a extremo y ajustes en la infraestructura de los microservicios.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| backend | main | `9cdfe7d` | Merge branch 'release/0.3.1' into main | Integración de la versión `release/0.3.1` en la rama principal. | 29/11/2026 |
| backend | main | `6abf585` | Merge branch 'feature/andrea-smartstay-tf' into develop. | Integración de los cambios de `feature/andrea-smartstay-tf` en `develop`. | 29/11/2026 |
| backend | main | `d976f63` | feat: add entity framework core package for database integration. | Incorporación del paquete Entity Framework Core para la integración con la base de datos. | 29/11/2026 |
| backend | main | `989e1a1` | fix(accommodations): resolve panorama assets from stored tour paths | Corrección de la carga de recursos panorámicos a partir de las rutas guardadas de los recorridos. | 28/11/2026 |
| backend | main | `89763ad` | feat(infra): expose individual swagger ui ports for all microservices | Habilitación de puertos individuales para consultar Swagger UI de cada microservicio. | 24/11/2026 |
| backend | main | `c576c6d` | feat(testing): add four-tier e2e test suite and test runner harness | Incorporación de una suite de pruebas de extremo a extremo de cuatro niveles y una herramienta para ejecutarlas. | 24/11/2026 |
| backend | main | `b039151` | feat(ui): integrate demo payment method activation and real-time purchase intent tracking | Integración de la activación del método de pago de demostración y del seguimiento de intenciones de compra en tiempo real. | 24/11/2026 |
| backend | main | `2421c0b` | feat(concierge): introduce purchase intents orchestration, candidate evaluator and resilient worker | Incorporación de la orquestación de intenciones de compra, la evaluación de candidatos y un proceso de trabajo tolerante a fallos en Concierge. | 24/11/2026 |
| backend | main | `f502288` | feat(payments): add demo payment method, atomic ledger movements and durable compensation consumer | Incorporación del método de pago de demostración, movimientos contables atómicos y un consumidor persistente para compensaciones. | 24/11/2026 |
| backend | main | `eabb7ea` | feat(bookings): implement transactional outbox, booking quotes, room locks and durable payment consumer | Implementación de outbox transaccional, cotizaciones de reservas, bloqueos de habitaciones y un consumidor persistente de eventos de pago. | 24/11/2026 |
| backend | main | `9770ad2` | feat(infra): configure mysql 8 service, healthchecks, seed fixes and dynamic dates in smoke test | Configuración de MySQL 8, verificaciones de salud, correcciones de datos iniciales y fechas dinámicas en las pruebas de humo. | 24/11/2026 |
| backend | main | `67323de` | Merge branch 'release/0.2.1' into main | Integración de la versión `release/0.2.1` en la rama principal. | 11/11/2026 |
| backend | main | `e308b39` | feat(sln): add new project for smartstay.database and configure build settings. | Incorporación de `SmartStay.Database` a la solución y configuración de su compilación. | 11/11/2026 |

**Frontend**

Se mejoró el registro de huéspedes, la interacción con Concierge y la exploración de habitaciones. En la aplicación móvil se incorporaron funcionalidades sin conexión, compartición mediante Nearby y bloqueo biométrico.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| frontend-web | main | `09c633e` | Merge branch 'release/0.3.1' into main | Integración de la versión `release/0.3.1` del frontend web en la rama principal. | 29/11/2026 |
| frontend-web | main | `99c76a7` | docs: finish version 2. | Actualización de la documentación para el cierre de la versión 2. | 29/11/2026 |
| frontend-web | main | `830e078` | Merge pull request #2 from 1ASI0728-9077-SmartStay-Movildev/feature/andrea-smartstay-tf | Integración de los cambios de `feature/andrea-smartstay-tf` mediante el PR #2. | 29/11/2026 |
| frontend-web | main | `410be7f` | feat(iam): connect guest registration to the web app | Conexión del registro de huéspedes con la aplicación web. | 28/11/2026 |
| frontend-web | main | `405bcaa` | feat(concierge): add prompt shortcuts and chat feedback | Incorporación de accesos rápidos para consultas y mensajes de respuesta en el chat de Concierge. | 28/11/2026 |
| frontend-web | main | `899b1bf` | feat(accommodations): enhance 3D and panoramic room exploration | Mejora de la exploración de habitaciones mediante vistas 3D y panorámicas. | 28/11/2026 |
| frontend-web | main | `62dd461` | feat(admin): implement admin panel mockup with dashboard, staff, guests, accommodations and navy theme | Implementación del mockup del panel administrativo con dashboard, personal, huéspedes, alojamientos y tema azul marino. | 11/11/2026 |
| frontend-web | main | `8537005` | Merge branch 'release/0.2.1' into main | Integración de la versión `release/0.2.1` del frontend web en la rama principal. | 11/11/2026 |
| frontend-web | main | `a3799a9` | Merge pull request #1 from 1ASI0728-9077-SmartStay-Movildev/feature/menu | Integración de los cambios de `feature/menu` mediante el PR #1. | 11/11/2026 |
| frontend-movil | main | `bf5bbfc` | Merge branch 'release/0.3.1' into main | Integración de la versión `release/0.3.1` de la aplicación móvil en la rama principal. | 29/11/2026 |
| frontend-movil | main | `2ded05c` | feat: tests. | Incorporación de pruebas en la aplicación móvil. | 29/11/2026 |
| frontend-movil | main | `e3ef0c9` | Merge pull request #5 from 1ASI0728-9077-SmartStay-Movildev/feature/mobile-offline-biometric | Integración de las funcionalidades móviles sin conexión y de autenticación biométrica mediante el PR #5. | 29/11/2026 |
| frontend-movil | main | `b671564` | Merge branch 'develop' into feature/mobile-offline-biometric | Actualización de `feature/mobile-offline-biometric` con los cambios de `develop`. | 29/11/2026 |
| frontend-movil | main | `cb0424f` | fix(mobile): harden Nearby bridge and local storage retries | Mejora del puente de comunicación Nearby y de los reintentos de almacenamiento local. | 15/11/2026 |
| frontend-movil | main | `515b028` | feat(mobile): add offline room cards, Nearby sharing and biometric lock | Incorporación de tarjetas de habitaciones disponibles sin conexión, compartición mediante Nearby y bloqueo biométrico. | 15/11/2026 |
| frontend-movil | main | `d9e01a4` | Merge pull request #4 from 1ASI0728-9077-SmartStay-Movildev/develop | Integración de los cambios de `develop` mediante el PR #4. | 15/11/2026 |
| frontend-movil | main | `f7d68b1` | Merge pull request #3 from 1ASI0728-9077-SmartStay-Movildev/feature/add-ai-suggestion-and-profile-personalization | Integración de las sugerencias con IA y la personalización del perfil mediante el PR #3. | 15/11/2026 |
| frontend-movil | main | `f3e4770` | feat> Add ai suggestion and profile personalization | Incorporación de sugerencias con inteligencia artificial y personalización del perfil del usuario. | 15/11/2026 |

#### 7.2.1.4. Testing Suite Evidence for Sprint Review. 

Durante el Sprint 2 se incorporaron pruebas automatizadas en el backend y la aplicación. En el backend se añadió una suite de pruebas de extremo a extremo de cuatro niveles y una herramienta para ejecutarlas.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| backend | main | `c576c6d` | feat(testing): add four-tier e2e test suite and test runner harness | Incorporación de una suite de pruebas de extremo a extremo de cuatro niveles y una herramienta para ejecutarlas. | 24/11/2026 |
| frontend | main | `2ded05c` | feat: tests. | Incorporación de pruebas en la aplicación móvil. | 29/11/2026 |

#### 7.2.1.5. Execution Evidence for Sprint Review.

A continuación, se muestra un video con los avances realizados durante el Sprint 2.

Video del sprint2:

<img src="assets/images/cap7/video-execution-2.png" alt="cap7" style="height: 500px !important; width: 700px !important;">

Enlace del video: [Video Sprint2](https://youtu.be/ucHP2qAKgec)

Duración: 

#### 7.2.2.6. Services Documentation Evidence for Sprint Review.

Durante el Sprint 2 se completó la actualización de las dos arquitecturas emergentes de SmartStay, correspondientes a la Inteligencia Artificial y la visualización 3D. Se integraron mejoras en los servicios y las interfaces para la entrega final del proyecto.

Descripción del logro:

- Se actualizó Concierge con sugerencias mediante IA, accesos rápidos para consultas y mejoras en las respuestas del chat.
- Se incorporó la orquestación de intenciones de compra en Concierge, conectando la asistencia con los servicios de reservas y pagos.
- Se mejoró la exploración de habitaciones mediante vistas 3D y recorridos panorámicos.
- Se corrigió la carga de recursos panorámicos desde las rutas almacenadas en el backend.
- Se integraron los cambios en las versiones finales de las aplicaciones web y móvil.

#### 7.2.1.7. Software Deployment Evidence for Sprint Review.

El backend de SmartStay se preparó para la demo con Docker Compose. Los siete microservicios .NET, ActiveMQ y el gateway Nginx se ejecutan en una computadora del equipo. MySQL está alojado en filess.io, por lo que los datos se conservan al detener los contenedores.

- **Base de datos.** Se configuró una base MySQL compartida en filess.io y se aplicaron las migraciones. Los seis servicios que usan MySQL mantienen sus propias tablas e historial de migraciones. Concierge funciona sin base de datos. La conexión se configura con `MYSQL_CONNECTION_STRING` en un archivo `.env` local, excluido de Git.
- **Ejecución del backend.** Docker Compose levanta los servicios y Nginx reúne las rutas de la API en `http://localhost:8080`. Se verificaron el estado del gateway y el flujo de inicio de sesión, consulta del catálogo, creación, consulta y cancelación de una reserva.
- **Acceso para la demo.** Cloudflare Tunnel permite exponer el gateway mediante una URL HTTPS temporal. Esa dirección sirve como URL base para conectar el frontend. El acceso público depende de que la computadora, Docker y el túnel sigan activos.

Los pasos para iniciar el backend, comprobar `/health` y abrir el túnel quedaron documentados en el [README del backend](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/blob/67323de/README.md).

##### Ampliación de la exploración inmersiva integrada en main

La rama `feature/andrea-immersive-vr` se integró primero en backend y luego en frontend web el 30/11/2026.

| Repositorio | Cambio | Evidencia |
|---|---|---|
| Backend | Generación de puntos panorámicos desde el layout, persistencia de configuraciones y validación del grafo de escenas. | [c4815cc](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/c4815cc), [1dead97](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/1dead97), [merge cc56c3a](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/commit/cc56c3a) |
| Frontend web | Primera persona, WebXR, panoramas y diseñador administrativo integrado al inventario. | [a64a16b](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/a64a16b), [847fbf7](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/847fbf7), [merge 5e88424](https://github.com/1ASI0728-9077-SmartStay-Movildev/frontend-web/commit/5e88424) |

**Servicios.** Swagger documenta `GET` y `PUT /api/v1/rooms/{roomId}/exploration` para consultar y guardar la configuración. `POST /api/v1/rooms/{roomId}/exploration/preview` valida y devuelve la escena y el recorrido del borrador. Los visores siguen consumiendo `GET /api/v1/rooms/{roomId}/vr` y `GET /api/v1/rooms/{roomId}/tour`. Los endpoints administrativos requieren rol autorizado y alcance sobre el hotel.

**Validación.** Pasaron 126 pruebas de backend, incluida una integración HTTP con MySQL local, y 14 pruebas de frontend. Se comprobó la validación sin persistencia, la restricción de acceso a otro hotel, el rechazo de una revisión obsoleta, el guardado y la lectura pública. En Chromium se probó el flujo administrativo completo y la carga de un GLB de prueba. En el catálogo local se verificaron los recorridos ilustrativos de las habitaciones 101 y 201 y las imágenes existentes de la 102. La prueba de WebXR con casco físico sigue pendiente.

![Diseñador administrativo con un borrador validado y la vista previa panorámica en el entorno local](assets/images/cap7/web-designer-exploration-local.png)

**Estado de publicación.** El [workflow Docker del backend](https://github.com/1ASI0728-9077-SmartStay-Movildev/backend/actions/runs/46543753770) completó sus siete jobs y publicó imágenes en GitHub Container Registry. La migración `20261201000000_AddRoomExploration` se ejecutó en MySQL local de pruebas. La nueva versión de Accommodations requiere esa migración antes de iniciar en otro entorno. GitHub no registró un workflow del frontend para el merge y, en la verificación posterior, la URL pública de Azure Static Web Apps todavía servía la versión anterior.

#### 7.2.1.8. Team Collaboration Insights during Sprint 2.

Se crearon ramas específicas para cada actions (feature/[actions-entite-command/query]), permitiendo un trabajo paralelo organizado.

Cada miembro del equipo asumió la responsabilidad de desarrollar una o más secciones del Landing page y app web. Se realizaron commits frecuentes, registrando avances de manera continua y detallada. Las funcionalidades desarrolladas se integraron mediante Pull Requests hacia la rama develop con ayuda de la herramienta GitFlowHelper. Se mantuvo una comunicación constante mediante la plataforma Discord para coordinar avances y resolver dudas en tiempo real. Se aplicaron buenas prácticas de programación, control de versiones y colaboración en equipo.

***Backend***

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap7/Analytics_Colaborations_Backend_2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap7/Analytics_Commitss_Backend_2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

***Frontend web**

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap7/Analytics_Colaborations_Front_Web_2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap7/Analytics_Commitss_Front_Web_2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

