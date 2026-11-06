# Evidencias

Capturas tomadas en el entorno local (`http://127.0.0.1:8000`) el 05/11/2026.

## TP 2 · Monitor en tiempo real

**Página de inicio (`/`) → login**

![Login](images/01-login.png)

**`/servidor` con el indicador "Conectado"**

![Monitor conectado](images/02-servidor-conectado.png)

**Botón "Abrir calculadora": el programa se abre en el servidor y aparece la actividad**

![Calculadora](images/03-servidor-calculadora.png)

**Botón "Abrir Bloc de notas": dos líneas de actividad en vivo**

![Bloc de notas](images/04-servidor-bloc-actividad.png)

**`/graficos` al abrir la vista**

![Gráficos al inicio](images/05-graficos-inicio.png)

**`/graficos` con varios minutos de datos**

![Gráficos con datos](images/06-graficos-con-datos.png)

**Pestaña Red, filtro WS** — *pendiente de captura*

<!-- ![Red WS](images/08-red-websocket.png) -->

## TP 3 · Logging y detección de incidentes

**Panel de seguridad (`/seguridad`, usuario administrador)**

![Panel de seguridad](images/07-panel-seguridad.png)

**Log de seguridad** (`storage/logs/security-2026-11-05.log`), logins correctos registrados como INFO:

```
[2026-11-05 21:53:51] local.INFO: Authentication success {"ip":"127.0.0.1","guard":"web"}
[2026-11-05 22:01:22] local.INFO: Authentication success {"ip":"127.0.0.1","guard":"web"}
[2026-11-05 22:12:13] local.INFO: Authentication success {"ip":"127.0.0.1","guard":"web"}
```

### Pendientes de captura

| Archivo | Cómo obtenerla |
|---|---|
| `images/09-tests.png` | `php artisan test --filter=SecurityLoggingTest` (todo en verde) |
| `images/10-event-list.png` | `php artisan event:list` (el listener aparece una vez en `Login` y una en `Failed`) |
| `images/11-log-niveles.png` | Fallar 6 veces el login y abrir `storage/logs/security-*.log` (WARNING, ALERT y CRITICAL) |
| `images/12-error-429.png` | Después de 5 fallos, el sexto intento muestra la página 429 |
| `images/13-panel-con-fallos.png` | `/seguridad` después de los fallos (IP sospechosa como CRÍTICO) |
| `images/14-consultas-sql.png` | Las consultas de la sección 5 del [[TP3 Logging y Deteccion de Incidentes]] en DB Browser for SQLite |
| `images/15-panel-403.png` | Entrar con `usuario@monitor.test` y abrir `/seguridad` |

<!--
![Tests](images/09-tests.png)
![event:list](images/10-event-list.png)
![Log con niveles](images/11-log-niveles.png)
![Error 429](images/12-error-429.png)
![Panel con fallos](images/13-panel-con-fallos.png)
![Consultas SQL](images/14-consultas-sql.png)
![403 usuario común](images/15-panel-403.png)
-->
