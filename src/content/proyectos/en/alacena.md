---
titulo: "Alacena · Online store"
resumen: "Online home and kitchen store with its own admin panel, order statuses and bank transfer payment."
tipo: "propio"
cliente: "Personal project"
rol: "Full stack developer"
periodo: "Dec 2026"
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
    pie: "Product page with photos pulled from the supplier's link and the estimated delivery date"
  - src: /capturas/galeria/alacena-catalogo.webp
    ancho: 1600
    alto: 1000
    pie: "Catalog with a category filter and an Add button on each product"
  - src: /capturas/galeria/alacena-celular.webp
    ancho: 780
    alto: 1688
    pie: "The product page on a phone, with scrollable categories and the cart at the top"
---

## Problem

I wanted my own home and kitchen store, with the code in my hands and not built on someone else's platform. It also had to fit on shared hosting, where there are no timers and no processes that stay running.

## Solution

- I wrote the store with Node.js, Express 5 and MySQL. Pages are rendered on the server, and the browser JavaScript only adds details: adding to the cart without a reload, arrows on the shelves and the photo gallery. It has a home page with shelves by category, offers with a before price, search, product pages with photos and checkout without creating an account.
- Each order goes through statuses: awaiting payment, paid, ordered from the supplier, shipped with tracking and delivered. If nobody pays within 48 hours the order expires. Since the host keeps no timers, that check runs when someone visits the store.
- Bank transfer payment shows no bank details on the site. The customer confirms the order by email and I reply with the account. Card payment through SumUp (hosted payment page, verification by asking SumUp, and a webhook) is built and in test mode.
- To add a product I paste the supplier's link and the panel finds the photos on that page, downloads them and stores them in the database. It can also import several products at once.
- The admin panel is my own: a summary with urgent items first, a 30-day sales chart, order search, a timeline for each order and bulk actions on products.
- I published an XML product feed, JSON-LD structured data, robots.txt and sitemap.xml. For security I used scrypt password hashing, signed cookies, a CSP, origin checks on forms and attempt limits.
- I wrote the flow with the AliExpress API to create the supplier order, follow its payment and fetch tracking. It is not connected yet, so I place those orders by hand.

## Result

I built it and published it on Hostinger on December 6, 2026. It is online at shop.cbpfood.cl with 11 products in three categories, free shipping across Chile and checkout by bank transfer. Card payment is still in test mode.
