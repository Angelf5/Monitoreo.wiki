# Monitor de Servidor

**Programación IV · UTN FRRe · Cohorte 2026**
Alumno: **Arce Angel** · Docente: Lic. Fernando Aguirre

Aplicación Laravel que lee el estado del servidor (equipo, sistema operativo, disco, memoria, CPU, temperatura y tiempo encendido), lo envía en tiempo real por WebSocket y protege el acceso con un módulo de registro y detección de incidentes de autenticación.

![Monitor del servidor](images/02-servidor-conectado.png)

## Trabajos prácticos

| TP | Tema | Página |
|---|---|---|
| TP 1 | Métricas del servidor con *polling* cada 5 segundos | [README del repositorio](https://github.com/Angelf5/Monitoreo#tp-1--monitor-de-servidor-con-laravel) |
| TP 2 | Monitor en tiempo real: Reverb, Echo, eventos, botones y gráficos | [[TP2 Monitor en Tiempo Real]] |
| TP 3 | Logging y detección de incidentes de seguridad | [[TP3 Logging y Deteccion de Incidentes]] |

Todas las capturas están juntas en [[Evidencias]].

## Tecnologías

Laravel 13 · PHP 8.4 · SQLite · Laravel Reverb (WebSockets) · Laravel Echo · Chart.js · Monolog (RFC 5424) · PowerShell · XAMPP en Windows

## Cómo levantarlo

```powershell
cd C:\xampp\htdocs\monitor-servidor
composer install
npm install
npm run build
php artisan migrate
php artisan db:seed --class=SecurityUsersSeeder
```

Cuatro terminales en la carpeta del proyecto:

| Terminal | Comando | Qué hace |
|---|---|---|
| 1 | `php artisan reverb:start --debug` | Servidor WebSocket (puerto 8080) |
| 2 | `php artisan schedule:work` | Envía las métricas cada 5 segundos |
| 3 | `npm run dev` | Sirve el JavaScript (Echo y Chart.js) |
| 4 | `php artisan serve` | Servidor web (puerto 8000) |

| URL | Página |
|---|---|
| http://127.0.0.1:8000/ | Login (la raíz redirige al login) |
| http://127.0.0.1:8000/servidor | Monitor en tiempo real |
| http://127.0.0.1:8000/graficos | Gráficos en tiempo real |
| http://127.0.0.1:8000/seguridad | Panel de seguridad (solo administradores) |

Usuarios de prueba (solo entorno local): `admin@monitor.test` / `Admin1234!` y `usuario@monitor.test` / `Usuario1234!`.
