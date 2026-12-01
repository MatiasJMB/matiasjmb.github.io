---
titulo: "RANFOR · Venta de repuestos"
resumen: "Sistema de ventas por WhatsApp para una tienda de repuestos: cotizaciones, cobros, compras e inventario."
tipo: "cliente"
cliente: "RANFOR"
rol: "Desarrollador full stack"
periodo: "nov 2026 – presente"
anio: 2026
stack: ["NestJS", "Prisma", "MariaDB", "Vue 3", "TypeScript", "Pinia", "ONNX Runtime Web", "Tesseract.js", "Hostinger"]
filtros: [node, mysql]
imagen: "/capturas/ranfor.webp"
repo: null
demo: "https://app.ranfor.cl"
privado: true
orden: 2
galeria:
  - src: /capturas/galeria/ranfor-comparativo.webp
    ancho: 1600
    alto: 1000
    pie: "Consulta a dos proveedores: la oferta se sugiere desde su mensaje y la tienda la confirma"
  - src: /capturas/galeria/ranfor-chat.webp
    ancho: 1600
    alto: 1000
    pie: "Chat con respuesta automática, cotización en PDF y el vehículo detectado"
  - src: /capturas/galeria/ranfor-oscuro.webp
    ancho: 1600
    alto: 1000
    pie: "Patente y chasis leídos de las fotos, con los repuestos compatibles, en modo oscuro"
  - src: /capturas/galeria/ranfor-celular.webp
    ancho: 780
    alto: 1688
    pie: "El chat en el celular, con la patente leída"
---

## Problema

RANFOR vende repuestos e insumos automotrices en Rancagua. Llevaba el inventario en Excel y atendía por WhatsApp: el cliente mandaba la foto de la patente y del chasis, la tienda consultaba a sus proveedores y después cotizaba. Entre tantos chats se les quedaban clientes sin responder.

## Solución

- Desarrollé el sistema completo con NestJS, Prisma y MariaDB en el backend y Vue 3 con TypeScript en el frontend: inventario con compatibilidad por modelo y año, clientes y proveedores, cotizaciones en PDF, cobros con abonos y saldo, órdenes de compra y un inicio que ordena los pendientes por color según el tiempo de espera.
- Conecté WhatsApp con un webhook firmado (HMAC-SHA256). Los chats llegan con fotos, audios y notas de voz, y la tienda responde, cotiza y cobra sin salir de la conversación. Fuera de horario sale una respuesta automática.
- La patente se lee en el navegador desde la foto, con un modelo de detección ONNX que corre en el mismo equipo, y el chasis (VIN) con OCR. Con esos datos el sistema propone los repuestos compatibles del inventario.
- Cuando falta stock, una consulta sale a varios proveedores por WhatsApp. El sistema sugiere las ofertas a partir de sus respuestas y la tienda confirma la mejor antes de cotizar.
- Construí un motor propio de facturación electrónica (facturas, boletas, guías y notas de crédito y débito, con timbre y firma XML). Está en producción bloqueado, a la espera de la certificación con el SII.
- Seguridad: sesiones guardadas en la base, protección CSRF, CSP estricta, un rol de solo lectura, bloqueo de la cuenta tras varios intentos fallidos y credenciales cifradas con AES-256-GCM.
- Lo dejé como app instalable con avisos push, con la opción de respaldo diario en el Google Drive de la tienda, y lo desplegué en Hostinger.

## Resultado

Lo entregué en poco más de una semana y está en producción en app.ranfor.cl, con el WhatsApp de la tienda conectado. Tiene casi 3.000 pruebas automatizadas.
