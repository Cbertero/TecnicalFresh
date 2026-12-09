# Technical Fresh · Trazabilidad y Verificación de Visitas en Terreno

Proyecto semestral de **DSY1105 Desarrollo de Aplicaciones Móviles** (Duoc UC · **Evaluación Final Transversal — EFT**).

Aplicación móvil Android nativa que resuelve el problema de trazabilidad en la mantención y revisión de equipos de refrigeración (vitrinas freezer y conservadoras) en puntos de venta. Reemplaza el uso informal de WhatsApp, Excel y papel, evitando las *"visitas fantasma"* mediante verificación física con sensores nativos (GPS, cámara y escáner QR), y centraliza la supervisión en un microservicio propio en la nube.

---

## 👥 Equipo de Desarrollo

| Integrante | Rol en el Proyecto |
| :--- | :--- |
| **Claudio Bertero** | Arquitectura, modelos y repositorios de la app, integración con el microservicio (usuarios, visitas), seguridad, pruebas unitarias y APK firmado |
| **Felipe Durán** | UI/UX con Jetpack Compose, navegación y dashboards; microservicio Spring Boot (técnicos, usuarios, puntos de venta, activos) y despliegue |

---

## 🚀 Funcionalidades

### 1. Autenticación y registro
- **Login y registro solo contra el microservicio:** las cuentas se guardan en MySQL, por lo que un usuario puede ingresar desde cualquier teléfono. Sin internet no se puede iniciar sesión y el teléfono no guarda ninguna clave.
- **Indicador del servidor** en el login: muestra si el microservicio está en línea y permite reintentar si no hay conexión.
- **Seguridad de claves:** la app envía la clave por HTTPS y el servidor la almacena con **BCrypt**; el hash nunca se devuelve en las respuestas de la API.
- **Sesión persistente** con Jetpack DataStore Preferences.

### 2. Paneles por rol
- **Operario** (Técnico, Vendedor, Transportista): vitrinas asignadas, mis visitas, escáner QR y perfil.
- **Supervisor:** validación de visitas, administración de locales y activos, y asignación de locales al equipo.

### 3. Verificación en terreno
- **Escáner QR** (Google ML Kit) para abrir directamente la ficha de cada vitrina.
- **GPS:** calcula la distancia al local y marca la visita como verificada si está a menos de 150 m.
- **Evidencia fotográfica** obligatoria, enviada al servidor comprimida en Base64.
- **Control de cadena de frío:** alerta visual ante temperaturas críticas.
- **Clima del punto de venta (API externa):** temperatura, condición y humedad actuales del local, con aviso en días calurosos.

### 4. Supervisión y trazabilidad
- Las visitas se guardan en **MySQL**: lo que registra el técnico lo ve el supervisor desde su propio teléfono.
- Bandeja de revisión por estado (pendientes, validadas, rechazadas), con **validación o rechazo con motivo obligatorio**.
- Historial por operario y por vitrina.
- **Visitas sin conexión:** si no hay internet al guardar, la visita queda en una cola local (Room) y **WorkManager** la envía a MySQL apenas vuelve la conexión, aunque la app esté cerrada. Al confirmarse el envío, se borra del teléfono. En "Mis visitas" se avisa cuántas siguen pendientes.

### 5. Administración
- Alta de puntos de venta (con la ubicación GPS actual) y de activos frigoríficos.
- Asignación de locales a cada trabajador, con **modo sin conexión**: si no hay internet la asignación queda pendiente y se sincroniza sola al reconectar.

### 6. Experiencia de usuario
- Diseño adaptativo (Window Size Classes), modo oscuro y animaciones con Jetpack Compose.

---

## 🛠️ Tecnologías

- **App:** Kotlin, Jetpack Compose + Material 3, MVVM con StateFlow, Retrofit 2 + Gson + Coroutines, DataStore, Room (caché local y cola de envío), WorkManager, Play Services Location, ML Kit Barcode, Coil.
- **Microservicio:** Spring Boot, Spring Data JPA, MySQL, BCrypt (`spring-security-crypto`), desplegado en **Railway**.
- **API externa:** [Open-Meteo](https://open-meteo.com) (clima, sin clave de acceso).
- **Pruebas:** Kotest + MockK + kotlinx-coroutines-test + Robolectric + Compose UI Test, cobertura medida con JaCoCo.
- **Planificación y versiones:** Git y GitHub con GitFlow (`main`, `develop`, ramas `feature/T-xx`) y tablero Kanban en **GitHub Projects** (`TecnicalTech`).

---

## 🌐 Arquitectura y Endpoints

```
                    ┌──HTTPS──▶ Microservicio Spring Boot (Railway) ──▶ MySQL (Railway)
App Android ────────┤
 (Retrofit)         └──HTTPS──▶ API externa Open-Meteo (clima)
```

La app usa **dos clientes Retrofit independientes** (`RetrofitInstance` y `OpenMeteoInstance`), de modo que la API externa no interfiere con el microservicio propio.

### Microservicio propio

- **Repositorio:** [Fduran32/microservicoTecnicalFresh](https://github.com/Fduran32/microservicoTecnicalFresh)
- **URL base:** `https://microservicotecnicalfresh-production-c2a9.up.railway.app/`

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/v1/usuarios/registro` | Registra un usuario (clave guardada con BCrypt). `201` creado · `409` correo repetido |
| `POST` | `/api/v1/usuarios/login` | Inicia sesión. `200` con el usuario · `401` credenciales incorrectas |
| `GET` | `/api/v1/usuarios?rol=OPERARIO` | Lista usuarios (sin claves), opcionalmente por rol |
| `GET` | `/api/v1/puntos-venta` | Lista los puntos de venta |
| `POST` | `/api/v1/puntos-venta` | Crea un punto de venta |
| `GET` | `/api/v1/activos` | Lista los activos (vitrinas y conservadoras) |
| `GET` | `/api/v1/activos/{id}` | Obtiene un activo |
| `GET` | `/api/v1/activos/codigo/{codigo}` | Busca un activo por su código QR |
| `POST` | `/api/v1/activos` | Crea un activo |
| `POST` | `/api/v1/visitas` | Registra una visita (queda `PENDIENTE`) |
| `GET` | `/api/v1/visitas?usuarioId=&activoId=&estado=` | Lista visitas con filtros opcionales |
| `GET` | `/api/v1/visitas/{id}` | Detalle de una visita |
| `PUT` | `/api/v1/visitas/{id}/validar` | El supervisor valida la visita |
| `PUT` | `/api/v1/visitas/{id}/rechazar` | El supervisor rechaza la visita (motivo obligatorio) |
| `GET` | `/api/v1/tecnicos` | Lista las asignaciones de locales |
| `POST` | `/api/v1/tecnicos` | Asigna un local a un trabajador |
| `DELETE` | `/api/v1/tecnicos/{id}` | Elimina una asignación |

### API externa: Open-Meteo

| Método | Endpoint | Uso en la app |
| :--- | :--- | :--- |
| `GET` | `https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,relative_humidity_2m,weather_code&timezone=auto` | Clima actual en la ubicación del punto de venta, mostrado en el formulario de visita |

<img src="docs/img/api-externa-clima.png" alt="Clima del punto de venta obtenido de Open-Meteo" width="300">

### Persistencia

| Dato | Dónde se guarda |
| :--- | :--- |
| Usuarios, visitas, puntos de venta, activos y asignaciones | **MySQL en Railway** (microservicio) |
| Sesión del usuario | DataStore en el teléfono |
| Copia local para funcionar sin internet | Room: locales y activos, más las colas de **visitas** y asignaciones pendientes de envío |

---

## 🔑 Usuarios de Prueba

Todos usan la clave **`Clave123`**.

| Perfil / Cargo | Correo | Función principal |
| :--- | :--- | :--- |
| **Técnico de mantenimiento** | `tecnico@demo.cl` | Mantenciones, lectura QR y temperatura |
| **Vendedor** | `vendedor@demo.cl` | Visitas comerciales y estado de equipos |
| **Transportista** | `transportista@demo.cl` | Entregas, retiros y evidencia en terreno |
| **Supervisor de operaciones** | `supervisor@demo.cl` | Validación de visitas y administración |

---

## 📲 Pasos para Ejecutar

### Opción A: instalar el APK firmado
1. Descarga [`apk/TecnicalFresh-v1.0-release.apk`](apk/TecnicalFresh-v1.0-release.apk) en un teléfono con Android 8.0 o superior.
2. Permite la instalación de apps desconocidas e instálalo.
3. Inicia sesión con un usuario de prueba.

### Opción B: desde el código
1. Clona el repositorio:
   ```bash
   git clone https://github.com/Cbertero/TecnicalFresh.git
   ```
2. Ábrelo en Android Studio y espera la sincronización de Gradle.
3. Ejecuta la app en un emulador o teléfono (API 26+).

> La app ya apunta al microservicio en Railway, no es necesario levantarlo localmente.
> Para probar contra un microservicio local desde el emulador, cambia `BASE_URL` en `RetrofitInstance.kt` a `http://10.0.2.2:8081/`.

### Generar el APK firmado
```bash
./gradlew assembleRelease
```
El APK queda en `app/build/outputs/apk/release/app-release.apk`, firmado con la configuración de `keystore.properties`.

---

## 🔐 APK Firmado y Llave (.jks)

| Archivo | Ubicación |
| :--- | :--- |
| APK release firmado | [`apk/TecnicalFresh-v1.0-release.apk`](apk/TecnicalFresh-v1.0-release.apk) |
| Llave de firma | [`keystore/tecnicalfresh.jks`](keystore/tecnicalfresh.jks) (alias `tecnicalfresh`, RSA 2048, válida hasta 2051) |
| Configuración de firma | `signingConfigs` en [`app/build.gradle.kts`](app/build.gradle.kts), leyendo [`keystore.properties`](keystore.properties) |

**Creación de la llave en Android Studio:**

<img src="docs/img/asistente-firma.png" alt="Asistente de firma de Android Studio" width="450">

**Contenido de la llave (`keytool -list -v`):**

![Certificado de la llave](docs/img/keystore.png)

**Verificación del APK firmado (`apksigner verify`):**

![Verificación del APK firmado](docs/img/apk-firmado.png)

La huella SHA-256 del certificado (`44:F4:B1:34:...:9F:CB`) es la misma en la llave y en el APK, lo que confirma que el APK fue firmado con esta llave.

> ⚠️ El `.jks` y sus claves se incluyen en el repositorio porque la pauta de evaluación lo solicita. En un proyecto real **nunca** se suben a GitHub: se guardan fuera del repositorio o en un gestor de secretos.

---

## 🧪 Pruebas Unitarias y de UI

Escritas con **Kotest** (`FunSpec`), **MockK**, **Robolectric** y **Compose UI Test**; se ejecutan directamente en la JVM, sin necesidad de emulador.

| Capa | Qué se prueba | Técnica |
| :--- | :--- | :--- |
| Validadores, modelos, utilidades y navegación | Reglas de negocio, rutas y funciones puras | Entrada → salida esperada |
| Repositorios del microservicio (usuarios, activos, visitas, técnicos) | Respuestas correctas, errores HTTP (401, 409, 500) y falta de conexión | `mockkObject(RetrofitInstance)` |
| Cola de visitas sin conexión y WorkManager | Guardado en Room sin internet, envío a MySQL, borrado y reintentos | Mock de `VisitaPendienteDao` + `work-testing` |
| Repositorio de la API externa (clima) | Conversión de la respuesta, datos incompletos y fallos | Mock de `OpenMeteoApi` |
| ViewModels | Validaciones, mensajes, guardado, errores de red y navegación | Mocks + `Dispatchers.Main` de prueba |
| Pantallas Compose, Room, DataStore, GPS, QR y cámara | Renderizado de pantallas, interacciones, migraciones Room y servicios Android | **Robolectric** + **Compose UI Test** (`createComposeRule`) |

```bash
./gradlew testDebugUnitTest      # ejecutar las pruebas
./gradlew jacocoTestReport       # pruebas + reporte de cobertura
```
El reporte queda en `app/build/reports/jacoco/jacocoTestReport/html/index.html`.

**Resultados actuales:** 42 archivos de prueba (más de 440 casos con Kotest y Robolectric), 0 fallos y **~98 % de cobertura total** (incluyendo pantallas Compose, navegación, Room, WorkManager, DataStore, GPS, escáner QR y `FotoUtils`; solo se excluye código autogenerado por Android/Compose).

---

## 📋 Planificación y Evidencia de Trabajo Colaborativo

### Tablero Kanban (GitHub Projects)
- **Tablero:** [TecnicalTech (GitHub Projects)](https://github.com/users/Cbertero/projects/2)
- **Organización:** Columnas *Backlog*, *Ready*, *In progress*, *In review* y *Done*, con 25 issues completados (`T-01` a `T-23`) vinculados a sus ramas `feature/T-xx` y Pull Requests.

<img src="docs/img/tablero-github-projects.png" alt="Tablero Kanban TecnicalTech en GitHub Projects" width="700">

### Evidencia de commits por integrante (rama `main`, sin merges)

| Integrante | Repositorio App (`Cbertero/TecnicalFresh`) | Repositorio Microservicio (`Fduran32/microservicoTecnicalFresh`) | Aportes principales |
| :--- | :---: | :---: | :--- |
| **Felipe Durán** (`felip.duranm@duocuc.cl`) | 39 commits | 6 commits | Pantallas y dashboards en Jetpack Compose, navegación, estructura base del microservicio Spring Boot, módulos de técnicos, usuarios, puntos de venta y activos (backend y app), modo offline de asignaciones y filtro por local asignado |
| **Claudio Bertero** (`cbertero`) | 28 commits | 4 commits | Arquitectura MVVM, repositorios, módulo de visitas (foto Base64 y cola offline con WorkManager), seguridad con BCrypt, API externa Open-Meteo, suite de pruebas unitarias y UI (Kotest + MockK + Robolectric), despliegue en Railway y APK firmado |

- **Historial de contribuciones (App):** [Contributors · TecnicalFresh](https://github.com/Cbertero/TecnicalFresh/graphs/contributors)
- **Historial de contribuciones (Microservicio):** [Contributors · microservicoTecnicalFresh](https://github.com/Fduran32/microservicoTecnicalFresh/graphs/contributors)
