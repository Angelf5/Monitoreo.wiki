# TP 2 · Monitor de Servidor en Tiempo Real

**Programación IV · UTN FRRe · Cohorte 2026**

En el TP 1 la vista le preguntaba al servidor cada 5 segundos si había datos nuevos (*polling*). En este TP se invierte el sentido: **el servidor avisa**. Las métricas viajan por un **WebSocket** (Laravel Reverb) y llegan a todos los navegadores al mismo tiempo (Laravel Echo). Además se agregaron botones que abren programas en el servidor con una lista blanca, una lista de actividad en vivo y una vista de gráficos con Chart.js.

## Cómo encaja todo

```
MÉTRICAS · cada 5 segundos
schedule:work ──► metrics:broadcast ──► MetricsUpdated ──┐
                  (usa ServerMetrics)   canal server.metrics │
                                                          ├──► Reverb :8080 ──► Navegadores (Echo)
BOTONES · cuando alguien hace clic                        │
POST /demo/abrir ──► DemoController ──► AppOpened ────────┘
                     (lista blanca)     canal server.demo
```

Dos eventos y un mismo servidor WebSocket: todos los navegadores reciben lo mismo al mismo tiempo.

## Qué se implementó

| Paso | Qué | Archivo |
|---|---|---|
| 1 | Reverb y Echo instalados con `php artisan install:broadcasting`, `BROADCAST_CONNECTION=reverb` | `.env`, `resources/js/echo.js` |
| 2 | Evento de métricas (`ShouldBroadcastNow`, canal `server.metrics`) | `app/Events/MetricsUpdated.php` |
| 3 | Comando que lee `ServerMetrics` y dispara el evento | `app/Console/Commands/BroadcastMetrics.php` |
| 3 | Scheduler cada 5 segundos | `routes/console.php` |
| 4 | Demo activada a mano (`DEMO_APPS=true`, `config('app.demo_apps')`) | `.env`, `config/app.php` |
| 4 | Evento de actividad (canal `server.demo`) | `app/Events/AppOpened.php` |
| 4 | Controlador con lista blanca (`APPS`) | `app/Http/Controllers/DemoController.php` |
| 4 | Ruta con `whereIn` y `throttle:2,1` | `routes/web.php` |
| 5 | Vista en tiempo real: indicador de conexión, tarjetas, botones, actividad | `resources/views/servidor.blade.php` |
| 6 | Chart.js instalado y expuesto en `window.Chart` | `resources/js/app.js` |
| 6 | Componente reutilizable (tarjeta + `<canvas>`) | `resources/views/components/grafico-metrica.blade.php` |
| 6 | Vista de gráficos: CPU y memoria en línea, disco como medidor | `resources/views/graficos.blade.php` |
| Opcional | Tercer botón: **Paint** (`mspaint.exe`) en `APPS`, en el `whereIn` y en la vista | los tres archivos anteriores |

Mejoras de presentación: la "Última lectura" separa la fecha (dd/mm/aaaa) de la hora, que se destaca, y hay una barra de sesión con los botones **Panel de seguridad** y **Cerrar sesión** (ver [[TP3 Logging y Deteccion de Incidentes]]).

### Seguridad: por qué una lista blanca

El navegador nunca envía un comando: envía una **clave** (`calculadora`, `bloc` o `paint`) y el servidor la traduce con la constante `APPS`. Cualquier otra clave da 404, tanto en la ruta (`whereIn`) como en el controlador. Si el controlador ejecutara lo que manda el navegador, cualquier persona en la red podría correr cualquier comando en el servidor: **ejecución remota de comandos (RCE)**.

## Capturas

### Página de inicio (`/`)

La raíz redirige al login (agregado en el TP 3).

![Login](images/01-login.png)

### `/servidor` con el indicador "Conectado"

![Monitor conectado](images/02-servidor-conectado.png)

### `/servidor` con actividad en vivo

Al tocar **Abrir calculadora** y **Abrir Bloc de notas** el programa se abre en el servidor y la línea de actividad aparece en todas las pestañas abiertas.

![Calculadora abierta](images/03-servidor-calculadora.png)

![Bloc de notas y actividad](images/04-servidor-bloc-actividad.png)

### `/graficos` con datos

Al abrir la vista los gráficos arrancan vacíos y se van llenando con cada mensaje:

![Gráficos al inicio](images/05-graficos-inicio.png)

Con varios minutos de datos (CPU y memoria en línea, disco como medidor):

![Gráficos con datos](images/06-graficos-con-datos.png)

### Pestaña Red (filtro WS)

> **Pendiente de captura:** F12 → pestaña **Red** → filtro **WS** → clic en la conexión → sección **Mensajes**. Guardar la imagen como `images/08-red-websocket.png` y descomentar la línea de abajo.

<!-- ![Pestaña Red, filtro WS](images/08-red-websocket.png) -->

## Respuestas a las preguntas

**1. ¿Qué diferencia ven en la pestaña Red entre el TP 1 (polling) y este TP?**
En el TP 1 aparecía un pedido HTTP nuevo a `/api/metrics` cada 5 segundos, cada uno con su request, su respuesta y sus encabezados. En el TP 2 hay **una sola conexión WebSocket** (filtro WS) que queda abierta y, dentro de ella, en la sección *Mensajes*, llega un mensaje nuevo cada 5 segundos. El navegador no pide nada: solo recibe.

**2. ¿Qué pasa con la vista si detienen `reverb:start`? ¿Y si detienen `schedule:work`?**
Si se detiene **Reverb**, se corta el WebSocket: el indicador pasa a "Sin conexión" y los valores dejan de cambiar. Los botones abren el programa, pero la actividad no llega a nadie (el `dispatch` del evento falla porque Laravel no encuentra a Reverb). Pusher-js reintenta solo y se reconecta cuando Reverb vuelve.
Si se detiene el **scheduler**, la conexión sigue abierta ("Conectado"), pero nadie ejecuta `metrics:broadcast`: no llegan métricas nuevas y los valores quedan congelados. Los botones y la actividad siguen funcionando, porque `AppOpened` se dispara desde el controlador y no depende del scheduler.

**3. ¿Por qué PowerShell se ejecuta la misma cantidad de veces con 1 o con 30 personas mirando?**
Porque las métricas ya no las pide cada navegador. Las lee **un solo proceso** (el scheduler) cada 5 segundos, es decir 12 veces por minuto. Reverb toma ese único mensaje y lo reparte a todas las conexiones abiertas. La cantidad de espectadores solo cambia a cuántos se les reenvía el mensaje, no cuántas veces se lee el sistema.

**4. ¿Por qué `DemoController` usa una lista blanca en lugar de recibir el nombre del programa desde el navegador?**
Porque `popen()` ejecuta comandos en el servidor con los permisos de PHP. Si el nombre del programa viniera del navegador, cualquiera en la red podría mandar `cmd /c del ...` o descargar y ejecutar malware: eso es **ejecución remota de comandos (RCE)**. Con la lista blanca el navegador solo elige una clave y el servidor la traduce a un ejecutable fijo; cualquier otra clave da 404 en la ruta (`whereIn`) y en el controlador. Además la demo se activa a mano con `DEMO_APPS=true` y el `throttle:2,1` limita los clics.

**5. ¿Qué diferencia hay entre `ShouldBroadcast` y `ShouldBroadcastNow`?**
`ShouldBroadcast` no envía el evento en el momento: lo pone en la **cola** (`QUEUE_CONNECTION`, en este proyecto `database`) y hace falta `php artisan queue:work` para sacarlo y mandarlo a Reverb. Sirve para no demorar la respuesta HTTP cuando el envío es lento. `ShouldBroadcastNow` lo envía **inmediatamente**, en el mismo proceso que lo dispara. Se usa `Now` para no levantar un quinto proceso y para que la actividad aparezca al instante.

**6. ¿Por qué la vista de gráficos no necesitó ningún cambio en el servidor? ¿Qué ventaja tiene haber usado un componente?**
Porque escucha el **mismo canal** (`server.metrics`) y el mismo evento (`MetricsUpdated`) que el monitor. Reverb ya envía cada mensaje a todas las páginas suscriptas a ese canal: agregar otra pantalla es solo agregar otro "oyente". El servidor no sabe cuántas vistas hay, así que quien produce los datos queda desacoplado de quien los muestra.
El componente `<x-grafico-metrica>` permite escribir la tarjeta y el `<canvas>` **una sola vez** y usarlos tres veces cambiando solo los parámetros (`titulo`, `campo`, `color`, `tipo`). Un cambio de diseño se hace en un solo archivo y una métrica nueva es una línea más en la vista.

## Criterios de evaluación

| Criterio | Peso | Dónde se ve |
|---|---|---|
| Reverb instalado y evento `MetricsUpdated` | 20 % | `.env`, `app/Events/MetricsUpdated.php`, indicador "Conectado" |
| Comando y scheduler cada 5 segundos | 15 % | `BroadcastMetrics.php`, `routes/console.php`, hora de "Última lectura" |
| Vista que se actualiza en tiempo real | 20 % | Capturas de `/servidor` |
| Botones con lista blanca y actividad en vivo | 15 % | `DemoController.php`, capturas con calculadora y bloc |
| Gráficos con componente de Blade | 15 % | `grafico-metrica.blade.php`, capturas de `/graficos` |
| README y respuestas a las preguntas | 15 % | Esta página y el README del repositorio |
| Desafío opcional (Paint) | — | Tercer botón **Abrir Paint** |
