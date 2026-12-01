---
titulo: "RANFOR · Auto parts sales"
resumen: "WhatsApp sales system for an auto parts store: quotes, payments, purchasing and inventory."
tipo: "cliente"
cliente: "RANFOR"
rol: "Full stack developer"
periodo: "Nov 2026 – present"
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
    pie: "Request to two suppliers: the offer is suggested from their message and the store confirms it"
  - src: /capturas/galeria/ranfor-chat.webp
    ancho: 1600
    alto: 1000
    pie: "Chat with an automatic reply, a PDF quote and the detected vehicle"
  - src: /capturas/galeria/ranfor-oscuro.webp
    ancho: 1600
    alto: 1000
    pie: "Plate and VIN read from the photos, with the compatible parts, in dark mode"
  - src: /capturas/galeria/ranfor-celular.webp
    ancho: 780
    alto: 1688
    pie: "The chat on a phone, with the plate already read"
---

## Problem

RANFOR sells auto parts and supplies in Rancagua, Chile. It kept its inventory in Excel and served customers on WhatsApp: the customer sent a photo of the license plate and the VIN, the store asked its suppliers and then sent a quote. With so many chats, some customers were left without an answer.

## Solution

- I built the whole system with NestJS, Prisma and MariaDB on the backend and Vue 3 with TypeScript on the frontend: inventory with model and year compatibility, customers and suppliers, PDF quotes, payments with deposits and balances, purchase orders and a home screen that color-codes pending work by waiting time.
- I connected WhatsApp through a signed webhook (HMAC-SHA256). Chats arrive with photos, audio and voice notes, and the store replies, quotes and collects payment without leaving the conversation. Outside business hours an automatic reply goes out.
- The license plate is read in the browser from the photo, with an ONNX detection model that runs on the device, and the VIN with OCR. With that data the system suggests compatible parts from the inventory.
- When something is out of stock, a request goes to several suppliers on WhatsApp. The system suggests offers from their replies and the store confirms the best one before quoting.
- I built an in-house electronic invoicing engine (invoices, receipts, dispatch guides and credit and debit notes, with the tax stamp and XML signature). It is in production but locked, pending certification with Chile's tax authority (SII).
- Security: sessions stored in the database, CSRF protection, a strict CSP, a read-only role, account lockout after failed attempts and credentials encrypted with AES-256-GCM.
- I shipped it as an installable app with push notifications and an optional daily backup to the store's Google Drive, deployed on Hostinger.

## Result

I delivered it in just over a week and it is in production at app.ranfor.cl, with the store's WhatsApp connected. It has almost 3,000 automated tests.
