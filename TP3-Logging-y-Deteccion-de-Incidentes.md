# TP 3 · Logging y detección de incidentes

**Programación IV · UTN FRRe · Cohorte 2026** — Integración en el proyecto existente `monitor-servidor`

**Objetivo:** registrar los intentos de autenticación, detectar patrones de intentos fallidos y aplicar un bloqueo temporal, sin crear un proyecto nuevo ni reemplazar el flujo existente.

## 1. RFC 5424: niveles de gravedad

El RFC 5424 (IETF) define cómo estructurar y clasificar los mensajes de registro (Syslog). Laravel, por medio de Monolog, usa sus ocho niveles. Cuanto menor es el número, mayor es la gravedad.

| Nivel | Nombre | Uso en este TP |
|---|---|---|
| 0 | Emergency | — |
| 1 | **Alert** | 3–4 fallos desde una IP en 5 minutos (posible fuerza bruta) |
| 2 | **Critical** | Bloqueo temporal de una IP o de una cuenta |
| 3 | Error | — |
| 4 | **Warning** | Cada login fallido · intento desde una IP bloqueada |
| 5 | **Notice** | Exportación de evidencias |
| 6 | **Informational** | Login correcto |
| 7 | Debug | — |

El canal `security` tiene nivel mínimo `info`: registra del 0 al 6 y descarta DEBUG.

## 2. Datos de la integración

| Pregunta del TP | Respuesta |
|---|---|
| Versión | Laravel 13 |
| ¿Qué autenticador usa el proyecto? | Los TP 1 y 2 **no tenían login**. Se agregó uno mínimo con el guard `web` (sesión) de Laravel: `AuthController` con `Auth::attempt()`, sin Breeze ni Jetstream. `Auth::attempt()` dispara por sí mismo los eventos `Login` y `Failed`. |
| ¿En qué ruta se integró el middleware? | **`POST /login`** (nombre `login.attempt`) en `routes/web.php`. Solo esa ruta. |
| ¿Cómo se registra el listener? | Por *event discovery*: Laravel encuentra `app/Listeners/RecordSecurityAuthentication.php` por el type-hint `Login\|Failed`. No se agregó `Event::listen()` para no registrarlo dos veces (se verifica con `php artisan event:list`). |
| Base de datos y caché | SQLite y `CACHE_STORE=database` (persistente) |
| Rutas existentes | `/servidor`, `/graficos` y `POST /demo/abrir/{app}` siguen funcionando igual |

## 3. Reglas de detección

| Condición | Respuesta | Dónde |
|---|---|---|
| Login correcto | INFO `Authentication success` + registro `success` | Listener |
| Cada fallo (1–2) | WARNING `Authentication failed` + registro `failed` | Listener |
| 3–4 fallos por IP en 5 min | ALERT `Possible brute force` en el intento siguiente | Middleware |
| 5 fallos por IP en 5 min | Bloqueo de 10 min + CRITICAL `Temporary IP block` + HTTP 429 | Middleware |
| IP bloqueada | HTTP 429 + WARNING `Blocked login attempt` + registro `blocked` | Middleware |

**Detectar vs. bloquear:** el middleware evalúa el historial *antes* de cada intento. Por eso el quinto fallo se registra normalmente y recién el **sexto** intento se bloquea, aunque traiga la contraseña correcta. Detectar es registrar y clasificar (WARNING, ALERT) sin cortar el acceso; bloquear es la respuesta automática (429). Para bloquear en tiempo real habría que evaluar justo después de registrar el quinto fallo.

## 4. Implementación

| Parte | Archivo |
|---|---|
| Canal de logs `security` (daily, `info`, 30 días) | `config/logging.php` |
| Tabla `login_attempts` | `database/migrations/2026_11_05_200000_create_login_attempts_table.php` |
| Rol de administrador | `database/migrations/2026_11_05_200001_add_is_admin_to_users_table.php` |
| Modelo | `app/Models/LoginAttempt.php` |
| Listener (INFO / WARNING + base de datos) | `app/Listeners/RecordSecurityAuthentication.php` |
| Middleware (ALERT, bloqueo, CRITICAL, 429) | `app/Http/Middleware/SecurityLoginGuard.php` |
| Login y logout | `app/Http/Controllers/AuthController.php`, `resources/views/auth/login.blade.php` |
| Panel de seguridad | `app/Http/Controllers/SecurityDashboardController.php`, `resources/views/seguridad/panel.blade.php` |
| Permiso `viewSecurityDashboard` | `app/Providers/AppServiceProvider.php` |
| Barra de sesión | `resources/views/components/barra-sesion.blade.php` |
| Usuarios de prueba / datos simulados | `database/seeders/SecurityUsersSeeder.php`, `SecurityDemoSeeder.php` |
| Pruebas automatizadas | `tests/Feature/SecurityLoggingTest.php` |

**Minimización de datos:** la tabla guarda el **hash SHA-256 del email**, la IP, el estado, el user-agent y la fecha. Nunca guarda contraseñas, tokens ni códigos 2FA.

```php
Schema::create('login_attempts', function (Blueprint $table) {
    $table->id();
    $table->string('identifier_hash', 64)->nullable();
    $table->string('ip_address', 45);
    $table->string('status', 20);            // success | failed | blocked
    $table->string('user_agent', 255)->nullable();
    $table->timestamp('created_at')->useCurrent();
    $table->index(['ip_address', 'status', 'created_at']);
    $table->index(['identifier_hash', 'status', 'created_at']);
});
```

## 5. Panel y consultas

El panel `/seguridad` muestra los indicadores de las últimas 24 h (exitosos, fallidos, bloqueados), las IPs con 3 o más fallos en 5 minutos clasificadas como ALERTA o CRÍTICO, el ranking de IPs con más fallos y los últimos 20 eventos. Está protegido con `auth` + `can:viewSecurityDashboard`: un usuario sin rol de administrador recibe **403**.

![Panel de seguridad](images/07-panel-seguridad.png)

Consultas en SQLite (la base del proyecto). Se usa `localtime` porque la aplicación guarda la hora de Argentina:

```sql
-- Últimos eventos
SELECT * FROM login_attempts ORDER BY created_at DESC LIMIT 20;

-- Fallos acumulados por IP
SELECT ip_address, COUNT(*) AS total_fallos
FROM login_attempts WHERE status = 'failed'
GROUP BY ip_address ORDER BY total_fallos DESC;

-- IP sospechosas: 3 o más fallos en 5 minutos
SELECT ip_address, COUNT(*) AS total_fallos
FROM login_attempts
WHERE status = 'failed'
  AND created_at >= datetime('now', 'localtime', '-5 minutes')
GROUP BY ip_address
HAVING COUNT(*) >= 3
ORDER BY total_fallos DESC;
```

En MySQL la condición de tiempo es `created_at >= NOW() - INTERVAL 5 MINUTE`.

## 6. Pruebas obligatorias

Automatizadas en `tests/Feature/SecurityLoggingTest.php` y ejecutadas con `php artisan test --filter=SecurityLoggingTest`. Usan SQLite en memoria y caché `array`, así que no tocan la base real.

| Prueba | Resultado esperado | Test |
|---|---|---|
| Login válido | INFO y registro success | `test_login_valido_registra_info_y_success` |
| Dos contraseñas incorrectas | Dos WARNING y dos registros failed | `test_dos_contrasenas_incorrectas_generan_dos_warning_y_dos_failed` |
| Tres fallos en 5 min | ALERT en el intento siguiente | `test_tres_fallos_generan_alert_en_el_intento_siguiente` |
| Cinco fallos en 5 min | Bloqueo de 10 min en el intento siguiente | `test_cinco_fallos_bloquean_en_el_intento_siguiente` |
| Acceso con IP bloqueada | HTTP 429 y registro blocked | `test_ip_bloqueada_recibe_429_y_registro_blocked` |
| Después de 10 minutos | Se vuelve a admitir el intento | `test_despues_de_diez_minutos_se_vuelve_a_admitir` |
| El login sigue funcionando y no guarda datos sensibles | — | `test_el_login_existente_sigue_funcionando_y_no_guarda_datos_sensibles` |
| Panel protegido | Invitado → login · usuario común → 403 · admin → 200 | `test_panel_requiere_login_y_rol_admin` |

Las capturas de estas pruebas están en [[Evidencias]].

## 7. Análisis y toma de decisiones

Sobre los datos simulados de `SecurityDemoSeeder` (`php artisan db:seed --class=SecurityDemoSeeder`), que usan IPs reservadas para documentación (RFC 5737):

**¿Qué IP concentra más fallos?**
`203.0.113.50`: 8 fallos en unos 2 minutos, seguidos de 3 intentos `blocked`. Le siguen `198.51.100.23` (3 fallos) y `192.0.2.10` (1 fallo).

**¿Puede afirmarse que existe un ataque?**
No con certeza, pero `203.0.113.50` tiene el patrón típico de fuerza bruta o *password spraying*: muchos intentos en poco tiempo contra **cuatro cuentas distintas** (incluidas `root` y `soporte`, que no existen), con user-agent `python-requests` (un script, no un navegador) y sin ningún éxito. Es un incidente probable que justifica el bloqueo automático y una revisión. En cambio `198.51.100.23` falló 3 veces con **una sola cuenta** desde un navegador normal y después entró: es un usuario que se equivocó de contraseña, aunque dispare un ALERT. El umbral solo no alcanza para afirmar un ataque; hay que mirar el contexto.

**¿Qué consecuencias tendría bloquear una IP compartida?**
`192.0.2.10` representa un laboratorio, una oficina o una red con NAT, donde muchas personas salen con la misma IP. Con 5 fallos se bloquea a **todos** durante 10 minutos: una denegación de servicio causada por la propia defensa, que un atacante podría provocar a propósito. Por eso conviene combinar límites por IP y por cuenta, usar umbrales más altos para IPs conocidas y configurar *trusted proxies* (detrás de un proxy, `$request->ip()` devolvería la IP del proxy para todos).

**¿Qué otros indicadores usaría el equipo de seguridad?**
- Cantidad de cuentas distintas probadas desde una misma IP (*spraying*).
- Fallos sobre una misma cuenta desde muchas IPs (ataque distribuido), implementado como mejora.
- User-agent (scripts, herramientas conocidas), horario inusual, geolocalización y reputación de la IP.
- Intentos sobre cuentas inexistentes o privilegiadas (`admin`, `root`).
- Un éxito justo después de muchos fallos (posible contraseña adivinada).
- Correlación con otros registros (servidor web, firewall) en un SIEM como Wazuh o Splunk.

**¿Qué acciones deben ser automáticas y cuáles requieren revisión humana?**
- **Automáticas** (rápidas, reversibles y de bajo costo): registrar, clasificar con su nivel, el bloqueo temporal de 10 minutos y notificar.
- **Revisión humana** (alto impacto o difíciles de revertir): bloqueo permanente de una IP o rango, bloquear o resetear una cuenta, confirmar si es un incidente real, avisar a los usuarios, ajustar umbrales y cualquier decisión sobre IPs compartidas.

## 8. Actividad integradora: dos mejoras

**1. Detección por cuenta** (`SecurityLoginGuard`). Si un mismo email acumula 5 fallos en 15 minutos, **aunque vengan de IPs distintas**, se bloquea esa cuenta durante 10 minutos (CRITICAL `Temporary account block` + 429). Cubre el ataque distribuido que el límite por IP no detecta. La cuenta se identifica por el hash del email, y ese hash se usa también en los logins exitosos, así los fallos y los éxitos de una misma cuenta se pueden correlacionar. Riesgo: un atacante podría bloquear la cuenta de otra persona; por eso el bloqueo es temporal. Test: `test_mejora_deteccion_por_cuenta_desde_ips_distintas`.

**2. Exportación de evidencias** (botón **Exportar evidencias (CSV)**, ruta `GET /seguridad/exportar`, solo administradores). Descarga un CSV con los intentos de las últimas 24 h, calcula el **SHA-256 del archivo**, lo envía en el encabezado `X-Evidence-SHA256` y lo registra en el log (NOTICE `Evidence export`, con usuario, cantidad de filas y hash). Así se puede comprobar después que el archivo no fue modificado (cadena de custodia básica). Test: `test_mejora_exportacion_de_evidencias_con_hash`.

## 9. Decisión de seguridad adoptada

Se adoptó un esquema de **detección escalonada con bloqueo temporal automático**: WARNING en cada fallo, ALERT a partir del tercero y bloqueo de 10 minutos al quinto (por IP o por cuenta). El panel, con acceso restringido a administradores, queda para la revisión humana.

**Límites:** es un prototipo educativo. El conteo y el bloqueo no son atómicos (dos pedidos simultáneos pueden superar el umbral), no hay *trusted proxies* configurados y los registros no están protegidos contra modificación. En producción: `RateLimiter` con Redis, límites por IP y por cuenta, proxies confiables, una política de retención y almacenamiento de auditoría protegido.

## 10. Criterios de evaluación

| Criterio | Puntos | Dónde se ve |
|---|---|---|
| Integración sin alterar el login existente | 3 | Sección 2; rutas del TP 2 intactas; listener y middleware desacoplados del controlador |
| Canal y niveles de logging | 2 | Sección 1; `config/logging.php`; captura del log |
| Registro de eventos y persistencia | 4 | Listener, tabla `login_attempts`, panel con últimos eventos |
| Detección de patrones sospechosos | 4 | Middleware (ALERT), tabla de IPs sospechosas, detección por cuenta |
| Bloqueo temporal y pruebas | 3 | Sección 6; captura del 429 y de los tests |
| Panel o consultas protegidas | 2 | Sección 5; `can:viewSecurityDashboard`; 403 para usuario común |
| Análisis y conclusiones | 2 | Secciones 7, 8 y 9 |
| **Total** | **20** | |
