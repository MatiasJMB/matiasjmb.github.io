---
titulo: "Tonelaje360 · Marketplace de maquinaria"
resumen: "Marketplace de maquinaria pesada en beta: avisos con revisión previa, mensajes e ingreso por código."
tipo: "cliente"
cliente: "Tonelaje360"
rol: "Desarrollador full stack"
periodo: "dic 2026 – presente · Beta"
anio: 2026
stack: ["React", "TypeScript", "Vite", "Supabase", "PostgreSQL", "Edge Functions", "Cloudflare Workers", "Cloudflare R2", "Playwright"]
filtros: [react, supabase]
imagen: "/capturas/tonelaje360.webp"
repo: null
demo: "https://tonelaje360.cl"
privado: true
orden: 2.5
galeria:
  - src: /capturas/galeria/tonelaje360-busqueda.webp
    ancho: 1440
    alto: 900
    pie: "Buscador con pestañas Venta, Arriendo y Servicio, categorías y filtros a la izquierda (datos de demostración)"
  - src: /capturas/galeria/tonelaje360-aviso.webp
    ancho: 1440
    alto: 900
    pie: "Ficha de un aviso de demostración: vendedor verificado, stock confirmado y teléfono oculto hasta pedirlo"
  - src: /capturas/galeria/tonelaje360-ingreso.webp
    ancho: 560
    alto: 310
    pie: "Ingreso sin contraseña: el código de 6 dígitos llega por correo"
  - src: /capturas/galeria/tonelaje360-celular.webp
    ancho: 780
    alto: 1688
    pie: "La ficha del aviso en el celular, con la barra inferior de navegación"
---

## Problema

Tonelaje360 es un marketplace chileno para comprar, vender y arrendar maquinaria pesada, camiones y servicios. El cliente había armado un prototipo: un solo HTML de unas 4.500 líneas conectado a Supabase. Descargaba todo el catálogo al navegador y lo filtraba ahí, y la revisión de seguridad encontró fallas que había que corregir antes de abrir el sitio al público.

## Solución

- Partí del prototipo y escribí el front de nuevo con React 19, TypeScript estricto y Vite. Está dividido por dominios (ingreso, catálogo, avisos, mensajes, cuenta) y una regla de ESLint hace que solo la capa de acceso a datos hable con el servidor.
- La búsqueda se hace en el servidor: una función de Postgres filtra, ordena y pagina de a 24 avisos. Hay pestañas Venta, Arriendo y Servicio con su total, y la dirección refleja la búsqueda, por ejemplo /explorar/venta-excavadora-caterpillar.
- Construí la publicación de avisos, con fotos, documentos y un borrador que se guarda en el equipo. Todo aviso nuevo o editado pasa por una revisión del equipo antes de verse, y el vendedor recibe un correo con el resultado.
- Agregué mensajes entre comprador y vendedor, favoritos, la página pública de cada vendedor y la importación de inventario desde Excel o CSV.
- Armé la API en un Worker de Cloudflare. Las claves de Supabase quedan fuera del navegador, solo pasan las rutas de una lista cerrada y hay límites de solicitudes. Las fotos se guardan en Cloudflare R2.
- El teléfono del vendedor no viaja con los datos del aviso: se pide al servidor cuando el visitante toca ver teléfono, con un límite por hora. El ingreso no usa contraseña, sino un código de 6 dígitos que llega por correo.
- Amplié el backend que traía el prototipo con 21 migraciones: estados de los avisos solo por funciones, revisión, mensajes, correos y permisos. La base tiene más de 40 tablas, todas con RLS, y tareas programadas con pg_cron, como el vencimiento de avisos.
- Hice una auditoría de seguridad de la plataforma en un entorno local y publiqué las correcciones.

## Resultado

La plataforma está en beta cerrada, con acceso solo para las personas invitadas. En tonelaje360.cl está la página del prelanzamiento, donde ya se reciben inscripciones. El proyecto tiene más de 1.500 pruebas del front, más de 2.000 comprobaciones de base de datos y pruebas de punta a punta con Playwright. Lo que sigue es el panel del equipo, los pagos y la apertura al público.
