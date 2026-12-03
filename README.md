# NeuroFlex VR — Proyecto Capstone

NeuroFlex integra un dashboard para profesionales, la consulta de sesiones de actividades en realidad virtual y un modelo experimental de clasificación de desempeño. Permite vincular sesiones, revisar métricas, solicitar informes PDF y registrar las acciones realizadas en el sistema.

Incluye captura sin conexión: un visor y un computador pueden comunicarse por una red local, conservar sesiones en SQLite y enviarlas a la API de NeuroFlex al recuperar la conectividad.

**El modelo clasifica rangos de desempeño en la actividad. Sus resultados no constituyen un diagnóstico cognitivo ni reemplazan la evaluación del especialista.**

**Integrantes:** Mauricio Galdames y Cristóbal de la Hoz.

## Documentación

| Guía | Contenido |
| --- | --- |
| [Guía técnica del dashboard](neuroflex-dashboard-master/README.md) | Instalación, configuración, roles, operación online/offline, pruebas y compilación Windows. |
| [Base de datos y relaciones](docs/base-de-datos.md) | Las 20 tablas locales, sus claves, cardinalidades y conservación de registros. |
| [Diagrama entidad–relación](docs/modelo-datos.svg) | Las 19 claves foráneas, con conexiones separadas e identificadas. |
| [Notebook del modelo activo](neuroflex_mlp_dropout_objetos_3clases.ipynb) | Preparación, entrenamiento, evaluación y exportación del MLP. |
| [Integración continua](.github/workflows/tests.yml) | Comprobaciones de Django y pruebas de Python y JavaScript. |

## Funcionalidades

- Inicio de sesión online con AWS Cognito y sincronización del perfil mediante la API externa.
- Roles `ADMIN` y `SPECIALIST`, con vistas y acciones diferenciadas.
- Gestión de usuarios y profesiones, vinculación de sesiones por código y consulta de métricas.
- Inferencia local con un pipeline MLP congelado de tres clases: `bajo`, `medio` y `alto`.
- Solicitud, aprobación, rechazo, generación y descarga controlada de informes PDF.
- Auditoría con exportaciones CSV/PDF e integración opcional de eventos con Wazuh.
- Acceso offline de especialistas previamente habilitados, emparejamiento por PIN y captura de métricas por LAN.
- Sincronización de sesiones pendientes con la API externa.
- Aplicación de escritorio Windows con pywebview, PyInstaller e instalador NSIS.
- Actualizador que consulta publicaciones de GitHub y verifica el SHA-256 del instalador descargado.

El repositorio contiene el dashboard y los experimentos de ML. **No incluye el proyecto Unity del visor ni la implementación o infraestructura del backend AWS.** Estos componentes son dependencias externas de los flujos que los utilizan.

## Arquitectura

```mermaid
flowchart LR
    VR["Aplicación VR externa"] -->|"Operación online"| API["API externa de NeuroFlex"]
    API <-->|"HTTP / JSON"| APP["Dashboard Django / escritorio"]
    COG["AWS Cognito"] -->|"Identidad y tokens"| APP
    VR -->|"API LAN de captura offline"| APP
    APP <-->|"Persistencia y cola local"| DB[("SQLite")]
    APP <-->|"Inferencia local"| ML["Pipeline MLP congelado"]
    APP --> PDF["Archivos PDF locales"]
```

| Componente | Responsabilidad |
| --- | --- |
| Django | Vistas, formularios, sesiones web, autorización por rol y coordinación de servicios. |
| SQLite | Perfiles, asociaciones de sesiones, auditoría, solicitudes de informe, catálogos y cola offline. |
| Cognito | Validación de credenciales online y emisión de tokens. |
| API de NeuroFlex | Operaciones remotas de usuarios, profesiones, términos, sesiones y sincronización. |
| MLP congelado | Estimación del rango de objetos correctos a partir de métricas de la sesión. |
| pywebview / PyInstaller / NSIS | Ventana de escritorio, empaquetado e instalador Windows. |

SQLite y Cognito cumplen funciones diferentes. Los usuarios locales no se crean offline para subirlos posteriormente a Cognito: el acceso offline se habilita después de una autenticación online exitosa y conserva un hash de contraseña, un perfil y una autorización temporal.

## Tecnologías y entorno de referencia

| Área | Tecnología |
| --- | --- |
| Backend | Python, Django 6.0.6 y SQLite. |
| Interfaz | Django Templates, Tailwind CSS y JavaScript. |
| Integraciones | AWS Cognito y clientes HTTP de la API externa. |
| Inferencia | NumPy, pandas, scikit-learn y joblib. |
| Escritorio | pywebview, PyInstaller y NSIS. |
| CI | Python 3.13 en Windows y Node.js 24 en Ubuntu. |

Los comandos se documentan para **Windows y Python 3.13**, coherentemente con el entorno de CI. Las dependencias del dashboard incluyen componentes de escritorio Windows; el archivo completo de requisitos no está verificado como instalación multiplataforma.

## Estructura

```text
Capstone_Macri/
├── README.md
├── docs/                                  # Documentación y diagrama de datos
├── neuroflex-dashboard-master/             # Aplicación Django y escritorio
│   ├── accounts/                          # Usuarios, roles, profesiones y login
│   ├── clinical_sessions/                 # Vinculación y consulta de sesiones
│   ├── dashboard/                         # Vistas por rol
│   ├── reports/                           # Solicitudes e informes PDF
│   ├── audit/                             # Auditoría y exportaciones
│   ├── terms/                             # Catálogo local de términos
│   ├── offline_mode/                      # Acceso offline, LAN y sincronización
│   ├── integrations/                      # Clientes Cognito/API y configuración
│   ├── ml/                                # Inferencia y artefactos congelados
│   ├── updater/                           # Actualización de escritorio
│   ├── installer/                         # Compilación e instalador NSIS
│   └── tools/                             # Simulador Quest y utilidades
├── neuroflex_mlp_dropout_objetos_3clases.ipynb
├── archivos_neuroflex/                    # Dataset publicado y experimento ONNX
├── build_dataset.py                      # Extracción desde JSON de sesiones
├── augment_dataset.py                    # Aumento sintético por sesión de origen
├── requirements.txt                      # Dependencias de experimentación
├── Fase 1/                               # Documentación y evidencias académicas
├── Fase 2/                               # Documentación y evidencias académicas
└── Fase 3/                               # Manual, presentación y evidencias de cierre
```

## Inicio rápido

Requisitos: Git, Python 3.13 y Node.js/npm. El login y los flujos online requieren una cuenta habilitada en Cognito, su perfil remoto y la configuración de la API correspondiente.

Desde PowerShell:

```powershell
git clone https://github.com/cr-delahoz/Capstone_Macri.git
Set-Location Capstone_Macri/neuroflex-dashboard-master
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edita `.env`: reemplaza `DJANGO_SECRET_KEY`, `COGNITO_CLIENT_ID` y `NEUROFLEX_API_BASE_URL` por los valores de tu entorno. Los valores de ejemplo no permiten iniciar sesión contra servicios reales.

```powershell
npm ci
npm run tailwind:build
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
```

Abre [el login local](http://127.0.0.1:8000/login/). Este comando inicia el servidor de desarrollo; no activa por sí mismo el descubrimiento UDP de visores del launcher de escritorio.

La [guía técnica](neuroflex-dashboard-master/README.md) desarrolla la configuración, la operación por LAN, la solución de problemas y el build.

## Persistencia local

El esquema actual contiene **20 tablas y 19 claves foráneas**, sin contar `sqlite_sequence`, una tabla interna de SQLite. Incluye tablas propias del proyecto y tablas técnicas de Django.

SQLite conserva usuarios y permisos, asociaciones de sesiones, métricas cacheadas, solicitudes de informes, auditoría, versiones de términos y la cola offline. Los PDF se guardan como archivos; la base de datos conserva su referencia. Las métricas y algunas instantáneas utilizan campos JSON.

El detalle de claves, relaciones `1:N`, autorización offline `1:0..1` y relaciones `N:M` mediante tablas intermedias se encuentra en [Base de datos y relaciones](docs/base-de-datos.md).

## Operación online y offline

### Con conexión

1. Cognito valida las credenciales.
2. El dashboard consulta el perfil remoto en la API y mantiene su copia local.
3. El especialista vincula una sesión por código y consulta las sesiones devueltas por la API.
4. La aplicación ejecuta inferencia local y gestiona las solicitudes de informe.

### Sin acceso a los servicios remotos

1. Un especialista previamente habilitado inicia sesión con su credencial local y una autorización offline vigente.
2. Abre el panel offline y empareja el visor mediante PIN.
3. El visor acepta los términos disponibles y crea una sesión. El especialista la confirma antes de que el visor envíe las métricas por la API LAN.
4. SQLite conserva la sesión hasta que se solicita su sincronización con conexión y un token válidos.

**Sin internet no significa sin red local:** el visor y el computador deben seguir conectados a la LAN. Este modo está orientado a captura y no reproduce todas las funciones del dashboard online.

## Modelo de machine learning

### Modelo activo

El dashboard carga [dropout_objects_model.joblib](neuroflex-dashboard-master/ml/model_artifacts/dropout_objects_model.joblib). El pipeline incluye su preprocesamiento ajustado y una red neuronal MLP implementada con NumPy y la interfaz de scikit-learn.

| Característica | Valor del artefacto versionado |
| --- | --- |
| Objetivo | Rango de `ObjetosInteractuadosCorrectamente`. |
| Capa oculta | 64 unidades. |
| Dropout durante entrenamiento | 25 %. |
| Épocas | 70. |
| Tamaño de lote | 128. |
| Operación del dashboard | Inferencia; no vuelve a entrenar el modelo. |

| Clase | Rango usado para construir la etiqueta |
| --- | --- |
| `bajo` | Hasta 3 objetos correctos. |
| `medio` | Más de 3 y hasta 6. |
| `alto` | Más de 6. |

Las entradas operativas son siete tiempos de la sesión y el tipo de escena. El conteo de objetos correctos es la variable objetivo y no se utiliza como predictor. El dashboard **no solicita ni lee la mano dominante**; conserva su columna histórica como valor ausente para el imputador del pipeline congelado.

### Datos y evaluación

El [dataset publicado](archivos_neuroflex/neuroflex_dataset_augmented.csv) tiene **6.000 filas y 117 grupos de origen** identificados por `source_session_id`. Las variantes aumentadas de una misma sesión no representan observaciones independientes. El notebook mantiene los grupos separados entre entrenamiento, validación y prueba.

Los [metadatos del artefacto](neuroflex-dashboard-master/ml/model_artifacts/dropout_objects_metadata.json) registran la evaluación del notebook:

| Métrica | Valor |
| --- | ---: |
| Accuracy | 0,5584 |
| Balanced accuracy | 0,5544 |
| F1 macro | 0,5599 |
| F1 ponderado | 0,5582 |

Estas cifras corresponden a las condiciones de evaluación del notebook. No son una medición de validez clínica ni una evaluación nueva del flujo operativo. La columna histórica de mano dominante siempre ausente en el dashboard debe tenerse en cuenta al comparar evaluación e inferencia.

### Experimentos adicionales

Los notebooks y el ONNX de `archivos_neuroflex/` son experimentos separados; el dashboard no carga ese ONNX. Sus objetivos y métricas no deben atribuirse al MLP activo.

Los requisitos de la raíz corresponden a experimentación y los de `neuroflex-dashboard-master/` a la aplicación. Mantén entornos separados: fijan versiones distintas de algunos paquetes. `build_dataset.py` requiere registros externos y contiene rutas locales que deben ajustarse antes de utilizarlo.

## Pruebas

Desde `neuroflex-dashboard-master/`, utiliza la configuración de pruebas y valores ficticios:

```powershell
$env:DJANGO_SETTINGS_MODULE = "config.test_settings"
$env:COGNITO_CLIENT_ID = "neuroflex-ci-test-client"
$env:NEUROFLEX_API_BASE_URL = "https://api.example.test"
$env:PYTHONUTF8 = "1"
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py test --noinput
npm test
```

`npm test` requiere haber ejecutado `npm ci`. Para volver a la configuración normal, cierra esa terminal o elimina las variables de pruebas; la [guía técnica](neuroflex-dashboard-master/README.md) incluye los comandos.

Las pruebas automatizadas no equivalen a comprobar el flujo completo con un visor y los servicios AWS reales.

## Datos y límites de operación

- No versionar `.env`, tokens, bases SQLite de usuarios, informes generados ni registros clínicos sin revisar su contenido. Los patrones de exclusión están en [.gitignore](.gitignore).
- El dataset publicado omite identificadores directos y fechas exactas; `source_session_id` conserva los grupos. Esto no sustituye una revisión de privacidad de nuevos datos o salidas de notebooks.
- Las sesiones offline no sincronizadas dependen del computador. Para recuperar una instalación se necesitan respaldos consistentes de su base de datos y sus archivos asociados.
- El actualizador apunta actualmente a `basstiago/neuroflex-dashboard`, no a este repositorio Capstone. Su canal está definido en el código y debe revisarse antes de distribuir otra publicación.
- La guía técnica documenta las excepciones de acceso a sesiones huérfanas, los límites conocidos de validación y el requisito externo del verificador de escritorio.
