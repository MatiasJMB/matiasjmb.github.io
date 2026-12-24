---
titulo: "MatIA · Asistente de desarrollo"
resumen: "Asistente que muestra mis agentes de programación como una oficina en pixel art y los coordina desde el celular."
tipo: "propio"
cliente: "Proyecto propio"
rol: "Desarrollador full stack"
periodo: "nov 2026"
anio: 2026
stack: ["Node.js", "JavaScript", "Canvas 2D", "Server-Sent Events", "Claude Agent SDK", "whisper.cpp", "Web Push", "Tailscale", "systemd"]
filtros: [node]
imagen: "/capturas/matia.webp"
repo: null
demo: null
privado: false
orden: 10
galeria:
  - src: /capturas/galeria/matia-pregunta.webp
    ancho: 1600
    alto: 1000
    pie: "Una sesión hace una pregunta y se responde desde el panel"
  - src: /capturas/galeria/matia-noche.webp
    ancho: 1600
    alto: 1000
    pie: "La oficina de noche: el cielo sigue la hora del día"
  - src: /capturas/galeria/matia-celular.webp
    ancho: 780
    alto: 1688
    pie: "El panel en el celular, como app instalable"
---

## Problema

Trabajo con varias sesiones de agentes de programación a la vez (Claude Code), cada una con sus subagentes. Desde la terminal costaba saber cuál esperaba una respuesta, cuál pedía un permiso y cuánto quedaba del límite de uso, sobre todo lejos del PC.

## Solución

- Escribí un servidor en Node.js, sin frameworks, que lee en solo lectura los registros de las sesiones y envía los cambios al panel con Server-Sent Events. Solo escucha en 127.0.0.1 y rechaza cualquier otro host.
- Dibujé la oficina con Canvas 2D en proyección isométrica: cada sesión es un personaje en su escritorio, el cielo sigue la hora y el clima real, y hay una sala de descanso con seis juegos animados.
- Agregué los encargos en segundo plano con el Agent SDK: le paso una tarea y el asistente la hace mientras yo sigo en otra cosa, de a una por vez. Cada encargo corre en su propio worktree de git, dentro de un sandbox de bubblewrap sin red, y su rama se integra sola cuando pasan las pruebas. La cola se frena al 90 % del límite de uso.
- Los permisos y las preguntas de las sesiones se responden con un botón desde el panel, y se puede hablar con el asistente con transcripción local (whisper.cpp).
- Lo dejé accesible desde el iPhone por Tailscale, como app instalable, con avisos Web Push implementados sin librerías (VAPID, ES256 y cifrado aes128gcm) y un bot de Telegram que envía los archivos.

## Resultado

Corre en mi PC como servicio de systemd y tiene más de 1.000 pruebas automatizadas. Las capturas salen de su modo demo, que usa datos ficticios.
