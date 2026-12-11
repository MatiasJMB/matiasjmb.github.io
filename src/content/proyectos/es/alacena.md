---
titulo: "Alacena · Tienda online"
resumen: "Tienda online de hogar y cocina con panel propio, pedidos por estados y pago por transferencia."
tipo: "propio"
cliente: "Proyecto propio"
rol: "Desarrollador full stack"
periodo: "dic 2026"
anio: 2026
stack: ["Node.js", "Express", "MySQL", "JavaScript", "Nodemailer", "Hostinger"]
filtros: [node, mysql]
imagen: "/capturas/alacena.webp"
repo: null
demo: "https://shop.cbpfood.cl"
privado: false
orden: 3.5
galeria:
  - src: /capturas/galeria/alacena-producto.webp
    ancho: 1600
    alto: 1000
    pie: "Ficha de producto con las fotos traídas desde el enlace del proveedor y la fecha estimada de llegada"
  - src: /capturas/galeria/alacena-catalogo.webp
    ancho: 1600
    alto: 1000
    pie: "Catálogo con filtro por categoría y el botón Agregar en cada producto"
  - src: /capturas/galeria/alacena-celular.webp
    ancho: 780
    alto: 1688
    pie: "La ficha en el celular, con las categorías deslizables y el carrito arriba"
---

## Problema

Quería una tienda propia de hogar y cocina, con el código en mis manos y sin armarla sobre una plataforma de terceros. Además tenía que caber en un hosting compartido, donde no hay timers ni procesos que queden corriendo.

## Solución

- Escribí la tienda con Node.js, Express 5 y MySQL. Las páginas se renderizan en el servidor y el JavaScript del navegador solo suma detalles: agregar al carrito sin recargar, flechas en las repisas y la galería de fotos. Hay inicio con repisas por categoría, ofertas con precio antes, búsqueda, fichas con fotos y compra sin crear cuenta.
- Cada pedido pasa por estados: esperando pago, pagado, pedido al proveedor, despachado con seguimiento y entregado. Si nadie paga en 48 horas el pedido vence. Como el hosting no mantiene timers, esa revisión corre cuando alguien visita la tienda.
- El pago por transferencia no muestra datos bancarios en la web. El cliente confirma el pedido por correo y yo le respondo con la cuenta. El pago con tarjeta por SumUp (página de pago alojada, verificación consultando a SumUp y webhook) está preparado y en modo de prueba.
- Al cargar un producto pego el enlace del proveedor y el panel busca las fotos de esa página, las descarga y las guarda en la base. También importa varios productos a la vez.
- El panel de administración es propio: resumen con lo urgente primero, gráfico de ventas de 30 días, búsqueda de pedidos, línea de tiempo de cada pedido y acciones masivas sobre productos.
- Publiqué un feed XML de productos, datos estructurados JSON-LD, robots.txt y sitemap.xml. Para la seguridad usé contraseñas con scrypt, cookies firmadas, CSP, verificación de origen en los formularios y límite de intentos.
- Dejé escrito el flujo con la API de AliExpress para crear el pedido al proveedor, seguir su pago y traer el seguimiento. Todavía no está conectado, así que esos pedidos los hago a mano.

## Resultado

Lo armé y lo publiqué en Hostinger el 6 de diciembre de 2026. Está en línea en shop.cbpfood.cl con 11 productos en tres categorías, envío gratis a todo Chile y compra con transferencia. La tarjeta sigue en modo de prueba.
