---
titulo: "Tonelaje360 · Marketplace de maquinaria"
resumen: "Marketplace de maquinaria pesada con búsqueda en el servidor, fichas de avisos e ingreso por código."
tipo: "cliente"
cliente: "Tonelaje360"
rol: "Desarrollador full stack"
periodo: "dic 2026 – presente"
anio: 2026
stack: ["React", "TypeScript", "Vite", "Supabase", "PostgreSQL", "Edge Functions", "Playwright", "AWS Amplify", "Cloudflare"]
filtros: [react, supabase, aws]
imagen: "/capturas/tonelaje360.webp"
repo: null
demo: "https://tonelaje.cl"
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

- Partí del prototipo y escribí el front de nuevo con React 19, TypeScript estricto y Vite. Está dividido por dominios (ingreso, catálogo, avisos, búsqueda, cuenta) y una regla de ESLint hace que solo la capa de acceso a datos hable con Supabase.
- La búsqueda se hace en el servidor: una función de Postgres filtra, ordena y pagina de a 24 avisos. Hay pestañas Venta, Arriendo y Servicio con su total, filtros por categoría, marca, región, año y precio, y la dirección refleja la búsqueda, por ejemplo /explorar/venta-excavadora-caterpillar.
- En la ficha del aviso el teléfono del vendedor no viaja con los datos: se pide al servidor cuando el visitante toca ver teléfono, con un límite de solicitudes por hora (15 sin sesión, 40 con sesión).
- El ingreso no usa contraseña. Llega un código de 6 dígitos al correo, enviado con Resend desde el dominio del sitio, y vence a los 10 minutos.
- Ajusté el backend que traía el prototipo con cinco migraciones nuevas (0011 a 0015): estados de los avisos solo por funciones, búsqueda paginada, índices y permisos. Una de las correcciones cierra un salto de moderación: un aviso suspendido podía volver a activo pasando por eliminado. La base tiene 40 tablas, todas con RLS, 6 Edge Functions y 6 tareas programadas con pg_cron, como el correo a los administradores y el vencimiento de avisos.
- Desplegué el front en AWS Amplify, con el DNS en Cloudflare y el backend en Supabase. tonelaje360.cl redirige a tonelaje.cl.

## Resultado

El sitio está en tonelaje.cl y hoy muestra una página de mantenimiento mientras preparo el lanzamiento. Detrás están el buscador, las fichas y el ingreso por código, con más de 500 pruebas unitarias del front, más de 1.000 pruebas de base de datos y pruebas de punta a punta con Playwright. Lo que sigue es la publicación de avisos, los mensajes y los pagos.
