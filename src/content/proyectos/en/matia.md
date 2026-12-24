---
titulo: "MatIA · Development assistant"
resumen: "Assistant that shows my coding agents as a pixel art office and coordinates them from my phone."
tipo: "propio"
cliente: "Personal project"
rol: "Full stack developer"
periodo: "Nov 2026"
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
    pie: "A session asks a question and it is answered from the panel"
  - src: /capturas/galeria/matia-noche.webp
    ancho: 1600
    alto: 1000
    pie: "The office at night: the sky follows the time of day"
  - src: /capturas/galeria/matia-celular.webp
    ancho: 780
    alto: 1688
    pie: "The panel on a phone, as an installable app"
---

## Problem

I work with several coding agent sessions at once (Claude Code), each with its own subagents. From the terminal it was hard to tell which one was waiting for an answer, which one needed a permission and how much of the usage limit was left, especially away from the PC.

## Solution

- I wrote a Node.js server, with no frameworks, that reads the session logs in read-only mode and pushes changes to the panel with Server-Sent Events. It only listens on 127.0.0.1 and rejects any other host.
- I drew the office with Canvas 2D in isometric projection: each session is a character at its desk, the sky follows the time and the real weather, and there is a break room with six animated games.
- I added background tasks with the Agent SDK: I hand over a task and the assistant works on it while I do something else, one at a time. Each task runs in its own git worktree, inside a bubblewrap sandbox with no network, and its branch is merged automatically once the tests pass. The queue pauses at 90 % of the usage limit.
- Session permissions and questions are answered with one button from the panel, and you can talk to the assistant with local transcription (whisper.cpp).
- I made it reachable from my iPhone through Tailscale, as an installable app, with Web Push notifications implemented without libraries (VAPID, ES256 and aes128gcm encryption) and a Telegram bot that sends files.

## Result

It runs on my PC as a systemd service and has more than 1,000 automated tests. The screenshots come from its demo mode, which uses fictional data.
