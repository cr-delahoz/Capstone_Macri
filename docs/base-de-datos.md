# Base de datos local de NeuroFlex

[Volver al proyecto](../README.md) · [Guía del dashboard](../neuroflex-dashboard-master/README.md) · [Abrir el diagrama SVG](modelo-datos.svg)

El dashboard utiliza SQLite para persistencia local. Django define el esquema mediante modelos y migraciones. En la versión documentada hay **20 tablas y 19 claves foráneas**, sin contar la tabla interna `sqlite_sequence`.

El esquema se contrastó con las migraciones del repositorio en una base de datos en memoria. El diagrama muestra claves y campos principales; no incluye todos los campos de cada tabla ni datos de usuarios o pacientes.

## Diagrama entidad–relación

Cada relación tiene un recorrido separado y un identificador `R01`–`R19`. Los puntos de conexión separados dentro de una fila PK representan la misma clave, no campos adicionales.

![Modelo entidad–relación de NeuroFlex](modelo-datos.svg)

Abre [el SVG](modelo-datos.svg) para ampliar las tablas y seguir las relaciones sin perder nitidez.

## Qué se almacena y dónde

| Componente | Información que conserva |
| --- | --- |
| SQLite local | Perfiles, permisos, asociaciones de sesiones, métricas cacheadas, solicitudes, auditoría, términos y cola offline. |
| Archivos locales | Los PDF generados, normalmente en `MEDIA_ROOT/reports/`. SQLite guarda su referencia mediante un `FileField`. |
| Cognito externo | Identidad y autenticación online. La copia local utiliza `cognito_sub` para relacionar el perfil con esa identidad. |
| API externa | Perfiles y catálogos remotos, consulta/confirmación de sesiones y recepción de sincronizaciones. Su backend no está incluido aquí. |

Los campos JSON de SQLite no sustituyen a Cognito ni a la API. Permiten conservar estructuras de métricas, metadatos e instantáneas de sesión dentro de los registros locales.

## Tablas del esquema

`PK` identifica un registro. `FK` referencia la clave de otra tabla. Los nombres siguientes son los nombres físicos utilizados por Django en SQLite.

### Cuentas y profesiones

| Tabla | PK | FK | Función |
| --- | --- | --- | --- |
| `accounts_customuser` | `id` | `profession_id → accounts_profession.id` | Perfil local, rol, permisos específicos, hash de contraseña y vínculo `cognito_sub`. |
| `accounts_profession` | `id` | Ninguna | Copia local del catálogo de profesiones. La profesión es una etiqueta, no un rol de autorización. |

### Sesiones, informes, auditoría y términos

| Tabla | PK | FK | Función |
| --- | --- | --- | --- |
| `clinical_sessions_specialistsession` | `id` | `specialist_id → accounts_customuser.id` | Asociación con una sesión externa; `session_id` es único. Conserva estado, términos y métricas cacheadas. |
| `reports_reportrequest` | `id` | `requested_by_id` y `reviewed_by_id → accounts_customuser.id` | Solicitud, solicitante, revisor, estado, instantánea y referencia del PDF. |
| `audit_auditlog` | `id` | `actor_id → accounts_customuser.id` | Acción, fecha, recurso, resultado, IP y metadatos de auditoría. |
| `terms_termsversion` | `id` | Ninguna | Versión, idioma, contenido, hash y publicación del catálogo local de términos. |

### Captura offline

| Tabla | PK | FK | Función |
| --- | --- | --- | --- |
| `offline_mode_offlinedevice` | `id` | `paired_by_id → accounts_customuser.id` | Dispositivo emparejado, propietario actual, hash de token y revocación. |
| `offline_mode_pairingrequest` | `pairing_id` | Ninguna | Solicitud temporal, PIN hasheado, vencimiento e intentos de confirmación. |
| `offline_mode_offlinetermsacceptance` | `token` | `device_id → offline_mode_offlinedevice.id` | Aceptación de términos de un dispositivo y control de consumo. |
| `offline_mode_offlinesession` | `session_id` | `device_id → offline_mode_offlinedevice.id`; `specialist_id → accounts_customuser.id` | Sesión local, métricas JSON, checksum, información de paciente y estado de sincronización. |
| `offline_mode_offlineaccessgrant` | `id` | `user_id → accounts_customuser.id` | Autorización temporal para acceso offline, fallos e intervalo de bloqueo. `user_id` es único. |

El `id` interno del dispositivo y su campo externo `device_id` son distintos. Las FK de las sesiones y aceptaciones apuntan al **`id` interno**.

### Grupos y permisos de Django

| Tabla | PK | FK | Función |
| --- | --- | --- | --- |
| `auth_group` | `id` | Ninguna | Grupos del sistema de permisos de Django. |
| `auth_permission` | `id` | `content_type_id → django_content_type.id` | Permisos asociados a un tipo de contenido. |
| `auth_group_permissions` | `id` | `group_id → auth_group.id`; `permission_id → auth_permission.id` | Tabla intermedia de grupos y permisos. |
| `accounts_customuser_groups` | `id` | `customuser_id → accounts_customuser.id`; `group_id → auth_group.id` | Tabla intermedia de usuarios y grupos. |
| `accounts_customuser_user_permissions` | `id` | `customuser_id → accounts_customuser.id`; `permission_id → auth_permission.id` | Tabla intermedia de usuarios y permisos directos. |

Estas tablas provienen de las capacidades de autorización heredadas de Django. La aplicación también comprueba explícitamente `CustomUser.role` y permisos específicos como `can_generate_pdf_without_approval`; no debe asumirse que el rol `ADMIN` es simplemente un registro de `auth_group`.

### Tablas técnicas de Django

| Tabla | PK | FK | Función |
| --- | --- | --- | --- |
| `django_admin_log` | `id` | `user_id → accounts_customuser.id`; `content_type_id → django_content_type.id` | Registro de acciones del administrador estándar de Django. Es distinto de la auditoría propia del dashboard. |
| `django_content_type` | `id` | Ninguna | Identificación de modelos para permisos y referencias genéricas. |
| `django_migrations` | `id` | Ninguna | Historial de migraciones aplicadas. |
| `django_session` | `session_key` | Ninguna | Sesiones web y datos serializados de autenticación/navegación. |

## Cardinalidades

- **Uno a muchos:** un especialista puede tener varias asociaciones de sesión, un usuario varios eventos de auditoría y un dispositivo varias sesiones offline.
- **Uno a cero o uno:** `OfflineAccessGrant.user` es un `OneToOneField`; un usuario puede no tener autorización offline y, cuando la tiene, conserva como máximo una.
- **Muchos a muchos:** usuarios–grupos, usuarios–permisos y grupos–permisos se implementan con las tres tablas intermedias. Cada una tiene dos FK y una restricción de unicidad del par.
- **Referencia opcional:** las FK que admiten `NULL` pueden quedar sin registro padre. En el diagrama se marcan con `?`.

La etiqueta `1:N` resume una relación uno a muchos; el lado de muchos puede tener cero registros. No implica que todo usuario deba tener sesiones o informes.

## Referencias que no son claves foráneas

No todos los campos terminados en `_id` crean una relación SQL:

| Campo | Naturaleza de la referencia |
| --- | --- |
| `SpecialistSession.session_id` | Identificador externo único; no es la PK de esa tabla. |
| `ReportRequest.session_id` | Identificador de sesión guardado como texto; no tiene FK a una tabla de sesiones. |
| `terms_version_id` en sesiones/aceptaciones | Texto e instantánea de términos; no tiene FK a `terms_termsversion`. |
| `PairingRequest.device_id` | UUID externo usado durante el emparejamiento; no tiene FK al dispositivo local. |
| `OfflineSession.acceptance_token` | UUID conservado como referencia, sin FK a la tabla de aceptaciones. |
| `OfflineSession.aws_session_id` | Identificador externo opcional, sin FK local. |
| `CustomUser.cognito_sub` | Identificador de identidad externa, sin FK a Cognito. |

Por ello, `terms_termsversion`, `offline_mode_pairingrequest`, `django_migrations` y `django_session` aparecen sin conexiones FK. Aunque `django_session` puede contener el identificador de autenticación dentro de sus datos serializados, no declara una FK a usuarios.

## Integridad y conservación de registros

Los modelos contienen restricciones de unicidad para identificadores y asociaciones. Por ejemplo, `SpecialistSession.session_id` es único, las versiones de términos no repiten el par versión/idioma y los informes evitan solicitudes activas duplicadas por sesión y solicitante.

Las políticas `on_delete` de los modelos determinan qué hace el ORM de Django al eliminar registros:

| Relación | Política | Efecto al eliminar el registro referenciado desde el ORM |
| --- | --- | --- |
| Sesión del especialista → usuario | `SET_NULL` | Conserva la sesión y deja el especialista sin asociar. |
| Solicitud de informe → solicitante/revisor | `SET_NULL` | Conserva la solicitud y la referencia de archivo. |
| Auditoría → actor | `SET_NULL` | Conserva el evento aunque se elimine el perfil. |
| Dispositivo/sesión offline → usuario | `SET_NULL` | Conserva el registro con la referencia de usuario vacía. |
| Autorización offline → usuario | `CASCADE` | Elimina la autorización al eliminar al usuario. |
| Sesión/aceptación offline → dispositivo | `PROTECT` | Impide eliminar el dispositivo mientras esas referencias lo protejan. |

Estas son políticas del **ORM**, no una afirmación de que SQLite tenga cláusulas físicas `ON DELETE SET NULL` equivalentes. La inspección del esquema SQLite muestra `NO ACTION`; las operaciones directas por SQL no deben asumirse equivalentes a las eliminaciones realizadas mediante Django.

Eliminar un perfil local tampoco elimina la identidad remota de Cognito. Son operaciones distintas.

## Métricas JSON y archivos

`SpecialistSession.metrics` y `OfflineSession.metrics` permiten conservar métricas como un objeto JSON. `ReportRequest.session_snapshot` guarda una instantánea para generar el informe y `AuditLog.metadata` conserva contexto del evento.

La flexibilidad del JSON exige validación en los servicios. La API LAN actual comprueba las claves requeridas, pero no valida de forma completa los tipos y rangos de todos sus valores. Almacenar un JSON no demuestra que sus métricas sean válidas.

Los PDF se guardan como archivos en `MEDIA_ROOT/reports/`. Respaldar solo SQLite conserva las referencias, pero no copia esos archivos. La configuración de datos y las ubicaciones se explican en la [guía técnica](../neuroflex-dashboard-master/README.md).

## Fuentes del esquema

- [Modelos de cuentas](../neuroflex-dashboard-master/accounts/models.py).
- [Modelos de sesiones](../neuroflex-dashboard-master/clinical_sessions/models.py).
- [Modelos de informes](../neuroflex-dashboard-master/reports/models.py).
- [Modelo de auditoría](../neuroflex-dashboard-master/audit/models.py).
- [Modelos offline](../neuroflex-dashboard-master/offline_mode/models.py).
- [Modelo de términos](../neuroflex-dashboard-master/terms/models.py).

Cuando se modifiquen modelos o migraciones, deben revisarse el diagrama, el inventario y las cardinalidades de esta guía.
