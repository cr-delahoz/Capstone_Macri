# NeuroFlex Dashboard — Guía técnica

Aplicación Django distribuible como escritorio Windows para consultar sesiones de NeuroFlex VR, ejecutar inferencia local de desempeño, gestionar informes PDF y registrar auditoría. Incluye captura offline por LAN y sincronización con una API externa.

[Volver al proyecto](../README.md) · [Modelo de datos](../docs/base-de-datos.md) · [Diagrama ER](../docs/modelo-datos.svg)

## Entorno y dependencias

El entorno de referencia del proyecto utiliza Windows, Python 3.13 y Node.js 24. Django está fijado en 6.0.6 y declara Python >= 3.12; CI ejecuta las pruebas del dashboard en Python 3.13. Los requisitos incluyen componentes Windows de pywebview/pythonnet: no se ha validado el archivo completo como instalación multiplataforma.

- [requirements.txt](requirements.txt): dependencias de la aplicación, inferencia y empaquetado.
- [package-lock.json](package-lock.json): dependencias de Tailwind y pruebas JavaScript; instalar con `npm ci`.
- [Requisitos de la raíz](../requirements.txt): experimentación de ML. Utilizar otro entorno, porque fija versiones distintas de pandas y XGBoost.
- Para el instalador: NSIS 3.x en `C:\Program Files (x86)\NSIS\makensis.exe` y WebView2 Runtime en el equipo que ejecuta la aplicación.

## Instalación local en Windows

Los comandos siguientes parten de `neuroflex-dashboard-master/`. No requieren activar el entorno virtual ni modificar la política de ejecución de PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edita `.env` antes de iniciar sesión. Configuración mínima de ejemplo:

```dotenv
DJANGO_SECRET_KEY=reemplazar-por-una-clave-aleatoria
DJANGO_DEBUG=True
COGNITO_REGION=us-east-1
COGNITO_CLIENT_ID=reemplazar-por-el-client-id-del-entorno
NEUROFLEX_API_BASE_URL=https://api-del-entorno.example/dev
```

Puedes generar una clave local con:

```powershell
.\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(50))"
```

Después:

```powershell
npm ci
npm run tailwind:build
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
```

Abre [http://127.0.0.1:8000/login/](http://127.0.0.1:8000/login/). `npm run tailwind:watch` recompila los estilos durante desarrollo.

Para el login online necesitas una identidad válida en Cognito y un perfil remoto habilitado en la API con el mismo `sub`. Ejecutar `createsuperuser` solo crea un usuario Django local; no provisiona esa identidad ni sustituye los requisitos del login del dashboard.

El servidor de desarrollo anterior no activa el descubrimiento UDP de visores. La operación de escritorio y LAN se explica más adelante.

## Configuración

[config/settings.py](config/settings.py) carga `.env` desde el directorio de datos y desde la raíz de la aplicación. Las variables ya presentes en el entorno del proceso no se sobrescriben. [RuntimeConfig](integrations/services/runtime_config.py) mantiene la configuración editable de API, cliente Cognito y token GitHub.

| Variable | Uso y valor predeterminado |
| --- | --- |
| `DJANGO_SECRET_KEY` | Clave de firma de Django. Configurar una clave propia; el valor de desarrollo no es adecuado para distribuir instalaciones. |
| `DJANGO_DEBUG` | `True` en desarrollo; el instalador NSIS escribe `False`. |
| `DJANGO_ALLOWED_HOSTS` | Lista de hosts separados por comas; predeterminado `*`. La restricción adicional de localhost se aplica mediante middleware. |
| `COGNITO_REGION` | Región del cliente Cognito; predeterminado `us-east-1`. |
| `COGNITO_CLIENT_ID` | App client del entorno de Cognito. Necesario para el login online. |
| `NEUROFLEX_API_BASE_URL` | Base de la API, incluido el prefijo de etapa si existe. Necesaria para operación remota. |
| `NEUROFLEX_DATA_DIR` | Raíz de los datos locales. Definirla en el entorno antes de iniciar Django. Sin ella se utiliza la raíz del dashboard. |
| `GITHUB_TOKEN` | Token opcional que el actualizador puede enviar a GitHub. No es una credencial de Cognito. |
| `OFFLINE_ACCESS_DAYS` | Vigencia del acceso offline tras un login online; predeterminado 15 días. |
| `LAN_HTTP_PORT` | Puerto HTTP del launcher; predeterminado 8000. Para cambiarlo, definirlo en el entorno antes de iniciar el launcher. |
| `LAN_DISCOVERY_ENABLED` | `1` por defecto; permite el descubrimiento cuando lo inicia el launcher. |
| `FAKE_SESSIONS` | `1` activa fixtures de listado/detalle de sesiones. No evita Cognito ni la confirmación remota de códigos. |
| `SESSION_DATA_SOURCE` | Fuente de `SessionDataService`; solo implementa `local`. No cambia las vistas online a otro proveedor. |
| `SESSION_LOCAL_DATA_PATH` | Ruta del proveedor JSON conservado para uso local. Las vistas clínicas online actuales consultan la API externa. |
| `WAZUH_AUDIT_LOG_PATH` | Archivo JSONL opcional para exportar eventos de seguridad a Wazuh. |
| `WAZUH_AUDIT_HASH_KEY` | Clave de pseudonimización para esa exportación, si se configura. |

`COGNITIVE_MODEL_MODE` no selecciona modelos alternativos: settings fija `three_class_objects_dropout`.

El editor de configuración del login utiliza el endpoint JSON `/local-config/` para leer o editar API base, client ID y token GitHub. Su validación actual exige un token de al menos 70 caracteres para la primera escritura desde ese editor. Esto es una limitación del editor: en `.env`, el token GitHub puede quedar vacío.

Los cinco intentos de login/PIN, el bloqueo de 15 minutos, el TTL del PIN de 180 segundos y el puerto UDP 48100 están definidos en settings; no son variables de entorno. `LAN_DISCOVERY_FORCE` es una señal interna del launcher: no debe añadirse a `.env` para el arranque normal.

## Organización del código

| Módulo | Responsabilidad |
| --- | --- |
| `accounts` | Login, perfiles locales, roles, profesiones, permisos PDF y administración de cuentas. |
| `dashboard` | Navegación y vistas por rol. |
| `clinical_sessions` | Clientes de consulta/confirmación, asociaciones locales y caché de métricas. |
| `reports` | Solicitudes, revisión, instantáneas, PDF y descargas autorizadas. |
| `audit` | Registro de eventos, exportaciones e integración Wazuh. |
| `terms` | Catálogo local sincronizado de versiones de términos. |
| `offline_mode` | Credenciales offline, dispositivos, API LAN, cola y sincronización. |
| `integrations` | Clientes HTTP/Cognito y configuración en memoria. |
| `ml` | Construcción de entradas, carga del pipeline e inferencia. |
| `updater` | Consulta de releases, descarga, comprobación SHA-256 y progreso. |

## Autenticación, autorización y roles

**Autenticación** comprueba la identidad. **Autorización** determina las acciones permitidas. El login online usa Cognito; Django mantiene la sesión web y comprueba roles/permisos locales.

### Inicio de sesión online

1. Cognito valida las credenciales mediante su cliente HTTP. Se contempla cambio de contraseña inicial y recuperación de contraseña.
2. El formulario obtiene el perfil con `GET /users/{sub}` y exige que esté activo y corresponda a la identidad autenticada.
3. El perfil remoto se refleja en `CustomUser`. Los roles `Administrator` y `Specialist` se traducen a `ADMIN` y `SPECIALIST`.
4. Los tokens se conservan en la sesión Django. Algunas operaciones pueden renovar el token mediante el servicio de cuentas.
5. Se intenta sincronizar el catálogo de términos. Un fallo en este catálogo no bloquea por sí mismo un login válido.
6. Se guarda un hash de la contraseña y se renueva `OfflineAccessGrant` para futuros accesos sin conexión.

La disponibilidad online se determina consultando `/health` de la API, con caché de 30 segundos. El usuario puede forzar modo offline o reintentar la conexión. Una API caída también puede provocar modo offline aunque el equipo tenga acceso a internet.

### Acciones por rol

| Acción | ADMIN | SPECIALIST |
| --- | --- | --- |
| Administrar perfiles, profesiones y permisos PDF | Sí | No; solo consulta su propio perfil. |
| Revisar auditoría y exportarla | Sí | No. |
| Aprobar o rechazar solicitudes de informe | Sí | No. |
| Vincular sesiones, consultar sus métricas e inferir | No en el flujo ordinario | Sí, para sus sesiones. |
| Solicitar y descargar sus informes | No en el flujo ordinario | Sí. |
| Captura offline y emparejamiento de visores | No | Sí, con acceso local vigente. |

**Excepciones implementadas:** el administrador puede consultar sesiones sin especialista asociado y generar/descargar informes huérfanos bajo las condiciones de sus vistas. Además, `can_generate_pdf_without_approval` habilita a un especialista para generar informes sin revisión manual.

Eliminar un usuario desde la aplicación elimina su perfil local. La eliminación de la identidad en Cognito no está implementada en esa acción; el código la conserva como trabajo pendiente.

## Sesiones online

Las vistas clínicas consultan la API mediante [external_session_client.py](clinical_sessions/services/external_session_client.py):

| Operación remota | Uso |
| --- | --- |
| `POST /sessions/confirm` | Confirmar `display_code` con el ID token del especialista. |
| `GET /sessions?confirmed_by_sub=...` | Listar sesiones del especialista; sigue la paginación de la API. |
| `POST /sessions/sync` | Recibir en el backend las sesiones capturadas offline. |

El detalle online busca la sesión dentro del listado del especialista; el cliente actual no utiliza un endpoint de detalle independiente. `SpecialistSession` guarda la asociación local, la instantánea de términos y, cuando están disponibles, las métricas cacheadas de sesiones completadas.

El proveedor JSON de [SessionDataService](clinical_sessions/services/session_data_service.py) sigue presente. No debe confundirse con la fuente de las vistas online actuales.

## Operación offline y LAN

### Requisitos

- Especialista activo que haya iniciado sesión online anteriormente y conserve un permiso offline vigente.
- Credencial local válida. La contraseña se comprueba contra su hash; no se guarda en texto plano.
- Visor y computador conectados a la misma LAN.
- Versión publicada de términos disponible en la caché local.
- Aplicación VR compatible con los endpoints LAN. Este repositorio incluye un [simulador Quest](tools/QuestSim/quest_simulator.py), no el proyecto Unity.

La autorización offline dura 15 días por defecto. Cinco intentos fallidos de login provocan un bloqueo de 15 minutos. El modo offline restringe la navegación al panel de captura, API LAN, recursos estáticos y login/logout; no ofrece todas las funciones administrativas y clínicas online.

### Flujo de captura

1. El especialista inicia sesión y abre la búsqueda de dispositivos en el panel offline.
2. El visor solicita emparejamiento con su UUID y un PIN de seis dígitos.
3. El especialista confirma el PIN. La solicitud tiene un TTL de 180 segundos y un máximo de cinco intentos.
4. El visor reclama una sola vez su token de dispositivo. El servidor conserva el hash del token.
5. El visor obtiene y acepta los términos publicados disponibles localmente.
6. Una aceptación válida permite crear la sesión. El servidor devuelve un `metrics_token`.
7. El especialista confirma la sesión; después el visor envía las métricas para completarla.
8. La sesión queda en la cola SQLite hasta solicitar su sincronización.

Estados principales: `PENDING → CONFIRMED → COMPLETED → SYNCING`. Los fallos de sincronización quedan en `ERROR` para permitir reintento.

### Endpoints locales

Todos llevan el prefijo `/api/lan/`:

| Método | Ruta | Uso |
| --- | --- | --- |
| POST | `pair/request` | Solicitar emparejamiento mientras la búsqueda está abierta. |
| GET | `pair/status/<uuid>` | Consultar la solicitud y reclamar el token. |
| GET | `device/ping` | Comprobar un dispositivo autenticado. |
| GET | `terms/current` | Obtener términos locales publicados. |
| POST | `terms/accept` | Registrar la aceptación del dispositivo. |
| POST | `sessions` | Crear una sesión usando la aceptación. |
| GET | `sessions/<uuid>/status` | Consultar estado con el token de métricas. |
| POST | `sessions/<uuid>/metrics` | Enviar métricas de la sesión confirmada. |

Los recursos autenticados del dispositivo utilizan `Authorization: Bearer ...`. Estado y métricas de sesión utilizan `X-Metrics-Token`. El contrato se implementa en [offline_mode/api/lan](offline_mode/api/lan).

### Arranque de escritorio

[neuroflex_launcher.py](neuroflex_launcher.py) configura el directorio de datos, aplica migraciones, inicia Django en `0.0.0.0:<LAN_HTTP_PORT>` y abre la interfaz en una ventana pywebview mediante localhost. El middleware reserva la interfaz web para conexiones locales y deja accesible `/api/lan/` a la red.

El launcher activa el descubrimiento UDP en el puerto **48100**. `manage.py runserver` normal no lo inicia. Para depurar únicamente HTTP LAN se puede iniciar `runserver 0.0.0.0:8000`, pero eso no añade el descubrimiento UDP ni convierte la interfaz en un dashboard web remoto.

### Sincronización

La acción de sincronización requiere disponibilidad de la API y un ID token vigente. Envía `POST /sessions/sync` con las métricas, identificadores, aceptación de términos y fecha de finalización.

- El servicio comprueba claves requeridas, checksum y la versión/hash de términos almacenados localmente.
- Las respuestas `200`, `201` y `409` se tratan como éxito. Tras registrar auditoría, se elimina la fila de la cola local en una transacción.
- Los errores de autorización detienen el proceso y requieren resolver la autenticación.
- Los fallos recuperables conservan la sesión para reintento. Un `SYNCING` abandonado se recupera después de cinco minutos.

La visibilidad de la cola sigue al propietario actual del dispositivo, `device.paired_by`. No debe interpretarse como una propiedad histórica inmutable de la sesión; véanse las limitaciones de aislamiento más abajo. La aplicación no garantiza sincronización automática permanente ni renovación de tokens uniforme en todos los flujos.

## Inferencia de machine learning

El único pipeline cargado por la aplicación es [dropout_objects_model.joblib](ml/model_artifacts/dropout_objects_model.joblib). Incluye imputación, escalado/codificación y una red MLP con una capa oculta de 64 unidades. El dropout del 25 % se utiliza en entrenamiento, no al ejecutar inferencia.

Las categorías estiman objetos correctos: `bajo` hasta 3, `medio` más de 3 y hasta 6, `alto` más de 6. **No son categorías de salud cognitiva ni un diagnóstico.** La aplicación presenta el resultado como experimental y provisional.

Entradas operativas de [performance_feature_builder.py](ml/services/performance_feature_builder.py):

| Variable | Descripción |
| --- | --- |
| `TiempoRespuestaPararse` | Tiempo de respuesta para pararse. |
| `TiempoActivoTarea` | Tiempo activo en la tarea. |
| `TiempoRespuestaPregunta1` | Tiempo de respuesta de la primera pregunta. |
| `TiempoRespuestaPregunta2` | Tiempo de respuesta de la segunda pregunta. |
| `TiempoRespuestaPregunta3` | Tiempo de respuesta de la tercera pregunta. |
| `TiempoCapturarNumero` | Tiempo de captura del número. |
| `TiempoTutorial` | Tiempo del tutorial. |
| `TipoEscena` | Categoría de escena. |

`ObjetosInteractuadosCorrectamente` es el objetivo de entrenamiento y no una entrada predictora. La aplicación no solicita ni lee la mano dominante. Su columna histórica permanece como `NaN` para conservar la compatibilidad con el imputador del pipeline congelado.

Flujo de inferencia:

```text
Métricas → construcción de entradas → pipeline congelado → probabilidades/clase → dashboard o PDF
```

Si faltan tiempos requeridos, no se puede cargar el modelo o sus probabilidades son inválidas, se devuelve un resultado no disponible; no debe interpretarse como desempeño cero. La carga valida el esquema de columnas y el orden de las tres clases.

La salida disponible incluye `predicted_class`, `classes`, `probabilities`, `predicted_class_probability`, `legacy_label`, `interpretation_status` y `warnings`. El contrato y las salidas no disponibles se implementan en [inference_service.py](ml/services/inference_service.py).

El [README general](../README.md) explica los datos, las particiones por grupo, las métricas guardadas y la diferencia respecto al experimento ONNX. El dashboard no reentrena al iniciar ni al consultar una sesión.

## Datos locales e informes

### Ubicaciones

| Elemento | Ubicación |
| --- | --- |
| SQLite en desarrollo | `db.sqlite3` en la raíz del dashboard, salvo `NEUROFLEX_DATA_DIR`. |
| Datos del escritorio | `%LOCALAPPDATA%\NeuroFlex\data`. |
| Configuración del escritorio | `.env` dentro de ese directorio de datos. |
| Archivos PDF | `MEDIA_ROOT/reports/`, normalmente `data/media/reports/` en escritorio. |
| Modelo congelado | `ml/model_artifacts/` dentro de los recursos de la aplicación. |

`PRIVATE_REPORTS_ROOT` está declarado en settings, pero el `FileField` actual utiliza el almacenamiento predeterminado y guarda los PDF en `MEDIA_ROOT/reports`. Las descargas se sirven mediante vistas autorizadas; el URLconf no publica `/media/` directamente.

### Solicitud y generación de informes

El flujo ordinario es: especialista solicita → `PENDING` → administrador aprueba o rechaza → generación → `GENERATED` o `ERROR`. El sistema captura una instantánea de la sesión para generar el documento. El permiso `can_generate_pdf_without_approval` permite la aprobación/generación automática.

Hay una restricción de unicidad para evitar solicitudes activas duplicadas de una misma sesión y solicitante. El PDF incluye la clase estimada y la aclaración de que no constituye un diagnóstico; no presenta una tabla de probabilidades del modelo.

Al eliminar un especialista se conservan asociaciones e informes mediante referencias `SET_NULL`. La administración de sesiones huérfanas requiere las condiciones implementadas en [reports/views.py](reports/views.py): para generar un informe deben existir métricas locales; para descargarlo como administrador el solicitante debe ser nulo.

La auditoría registra actor, acción, fecha, recurso, resultado, IP y metadatos. No equivale a almacenar todas las métricas de la sesión. El [modelo de datos](../docs/base-de-datos.md) describe estas relaciones y el alcance de la persistencia.

Para respaldar una instalación, conserva una copia consistente de `db.sqlite3` y de sus archivos de informes, junto con la configuración necesaria para recuperarla. Un respaldo de la base de datos no incluye automáticamente el contenido de los PDF. Realiza copias con la aplicación cerrada o mediante un procedimiento compatible con SQLite.

## Pruebas y comprobaciones

Para comprobar la configuración normal:

```powershell
.\.venv\Scripts\python.exe manage.py check
```

Para las pruebas, abre una terminal separada y utiliza valores ficticios como en CI:

```powershell
$env:DJANGO_SETTINGS_MODULE = "config.test_settings"
$env:COGNITO_CLIENT_ID = "neuroflex-ci-test-client"
$env:NEUROFLEX_API_BASE_URL = "https://api.example.test"
$env:PYTHONUTF8 = "1"
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py test --noinput
npm ci
npm test
```

Ejemplo de una suite acotada:

```powershell
.\.venv\Scripts\python.exe manage.py test offline_mode.tests -v 2
```

`config.test_settings` acelera las pruebas, utiliza un hasher de pruebas y cambia el tratamiento de migraciones. No debe usarse para ejecutar una instalación real. Cierra esa terminal al terminar o elimina las variables temporales:

```powershell
Remove-Item Env:DJANGO_SETTINGS_MODULE -ErrorAction SilentlyContinue
Remove-Item Env:COGNITO_CLIENT_ID -ErrorAction SilentlyContinue
Remove-Item Env:NEUROFLEX_API_BASE_URL -ErrorAction SilentlyContinue
```

[GitHub Actions](../.github/workflows/tests.yml) ejecuta las comprobaciones Django en Windows y las pruebas JavaScript en Ubuntu. Una suite aprobada no demuestra por sí sola el funcionamiento completo con AWS y un visor real.

## Compilación y distribución Windows

### Requisitos

- Entorno `.venv` o `venv` dentro del dashboard, con [requirements.txt](requirements.txt) instalado.
- Tailwind compilado y `manage.py check` correcto.
- NSIS en `C:\Program Files (x86)\NSIS\makensis.exe`.
- Configuración de servicios y WebView2 Runtime para probar la instalación final.

Desde la raíz del dashboard:

```powershell
npm ci
npm run tailwind:build
.\.venv\Scripts\python.exe manage.py check
.\installer\build_release.ps1 -Version "1.0.0"
```

[build_release.ps1](installer/build_release.ps1) ejecuta PyInstaller y NSIS, calcula el hash del instalador y genera:

```text
installer/upload-to-release/
├── NeuroFlex-Setup-1.0.0.exe
└── latest.json
```

[neuroflex.spec](neuroflex.spec) utiliza un build **onedir**: genera la carpeta `dist/neuroflex/`, con el ejecutable y sus dependencias. El `.exe` aislado no sustituye esa carpeta. El instalador NSIS incluye el conjunto completo y mantiene los datos de usuario fuera de los recursos compilados.

[Install-NeuroFlexDesktop.ps1](../Install-NeuroFlexDesktop.ps1) es una alternativa de instalación local que espera un build ya generado; no compila el proyecto.

Los recursos gráficos del instalador pueden regenerarse con `.\.venv\Scripts\python.exe installer/assets/build_assets.py` cuando se modifique su diseño.

### Verificador de escritorio

[tools/verify_desktop_build.py](tools/verify_desktop_build.py) comprueba módulos y artefactos incluidos en el ejecutable, exclusión de datos privados y funciones PDF. El comando previsto, después de compilar, es:

```powershell
.\.venv\Scripts\python.exe tools/verify_desktop_build.py --json output/desktop-build/verificacion.json
```

**Dependencia pendiente:** el script lee `../postman/metricas_ejemplo.json`, que no está incluido en este checkout. Por tanto, la verificación no es autónoma en una copia limpia: requiere disponer de ese fixture sintético compatible o corregir su dependencia antes de utilizarla como control de publicación. La existencia del comando no significa que el build haya sido verificado.

### Canal de actualización

El código consulta `https://api.github.com/repos/basstiago/neuroflex-dashboard/releases/latest`; el generador de `latest.json` también apunta a ese repositorio. Publicar una release en `Capstone_Macri` no cambia el destino del actualizador.

Antes de distribuir una versión, comprueba que el canal configurado sea el deseado. La release seleccionada por `/releases/latest` debe contener el instalador `.exe` y `latest.json` con el SHA-256 correspondiente. El cliente verifica el hash antes de ejecutar el instalador.

No es necesario forzar un tag llamado `latest`: el cliente utiliza el endpoint de la última release, no un tag con ese nombre. En desarrollo, la versión puede mostrarse como `unknown` si no existe el archivo `VERSION` esperado por el actualizador.

## Reconciliación de perfiles

El comando [reconcile_users](accounts/management/commands/reconcile_users.py) consulta usuarios mediante la API y refleja sus perfiles en SQLite. No consulta directamente las tablas remotas ni crea por sí solo una infraestructura Cognito.

```powershell
.\.venv\Scripts\python.exe manage.py reconcile_users --dry-run --token "TOKEN_ID_TEMPORAL"
.\.venv\Scripts\python.exe manage.py reconcile_users --resolve=report --token "TOKEN_ID_TEMPORAL"
.\.venv\Scripts\python.exe manage.py reconcile_users --token "TOKEN_ID_TEMPORAL"
```

Reemplaza el marcador por un ID token vigente de administrador. `--dry-run` y `--resolve=report` informan sin aplicar cambios; `--skip-orphans` oculta del informe los perfiles locales no encontrados en el listado remoto. La reconciliación no equivale a subir cuentas creadas offline a Cognito.

## Solución de problemas

| Síntoma | Comprobación |
| --- | --- |
| No puedo iniciar sesión online | Revisar client ID, región, base de la API y `/health`; comprobar identidad Cognito, perfil remoto y estado activo. |
| Un usuario Django local no entra al dashboard | El formulario online autentica contra Cognito y consulta el perfil de la API. Un usuario creado solo en SQLite no cumple esos pasos. |
| No puedo entrar offline en un equipo nuevo | Primero se requiere un login online exitoso y una autorización local vigente. |
| No hay términos para el visor | Conectarse e iniciar sesión online; comprobar que se haya sincronizado una versión publicada. |
| El visor no descubre el computador | Usar el launcher y comprobar la LAN, UDP 48100, HTTP 8000 o el puerto configurado y las reglas de acceso del equipo. |
| La interfaz web responde 403 desde otro equipo | La UI está restringida a localhost; solo la API LAN está destinada a conexiones del visor. |
| La sincronización pide autenticación | Revisar conectividad y volver a iniciar sesión online si el ID token ha vencido. |
| No aparece resultado del modelo | Revisar los siete tiempos requeridos, artefactos del pipeline y versiones de las dependencias. |
| No aparece una actualización | Comprobar `VERSION`, la release del canal real, sus assets y el acceso a GitHub. |
| Falla el verificador por un JSON ausente | Resolver el fixture externo señalado en la sección del verificador. |

## Limitaciones conocidas

- La cola offline se filtra por el propietario actual del dispositivo. Un reemparejamiento puede dar acceso a sesiones anteriores al nuevo propietario; la propiedad histórica requiere revisión antes de usar esa función como aislamiento entre especialistas.
- La revocación de dispositivos actualiza por su identificador sin comprobar su propietario en el servicio. El control por rol no sustituye esa comprobación por recurso.
- La recepción LAN comprueba las claves de las métricas, pero no implementa un esquema completo de tipos y rangos. No debe describirse como validación integral de los valores recibidos.
- El launcher utiliza `runserver` y HTTP para una aplicación local/LAN. Este mecanismo no constituye un despliegue web público preparado para producción.
- Las vistas de sesiones y sincronización no comparten una política uniforme de renovación automática de tokens.
- Los servicios AWS y el cliente Unity deben estar disponibles y ser compatibles; sus implementaciones no forman parte de este repositorio.
