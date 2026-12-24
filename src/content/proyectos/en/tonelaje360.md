---
titulo: "Tonelaje360 · Heavy equipment marketplace"
resumen: "Heavy equipment marketplace in beta: listings reviewed before going live, messaging and sign-in by code."
tipo: "cliente"
cliente: "Tonelaje360"
rol: "Full stack developer"
periodo: "Dec 2026 – present · Beta"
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
    pie: "Search with Sale, Rent and Service tabs, categories and filters on the left (demo data)"
  - src: /capturas/galeria/tonelaje360-aviso.webp
    ancho: 1440
    alto: 900
    pie: "A demo listing page: verified seller, confirmed stock and a phone number hidden until requested"
  - src: /capturas/galeria/tonelaje360-ingreso.webp
    ancho: 560
    alto: 310
    pie: "Passwordless sign-in: the 6-digit code arrives by email"
  - src: /capturas/galeria/tonelaje360-celular.webp
    ancho: 780
    alto: 1688
    pie: "The listing page on a phone, with the bottom navigation bar"
---

## Problem

Tonelaje360 is a Chilean marketplace for buying, selling and renting heavy equipment, trucks and services. The client had built a prototype: a single HTML file of about 4,500 lines connected to Supabase. It downloaded the whole catalog to the browser and filtered it there, and the security review found flaws that had to be fixed before opening the site to the public.

## Solution

- I started from the prototype and rewrote the frontend with React 19, strict TypeScript and Vite. It is split by domain (sign-in, catalog, listings, messages, account), and an ESLint rule makes sure only the data access layer talks to the server.
- Search runs on the server: a Postgres function filters, sorts and paginates 24 listings at a time. There are Sale, Rent and Service tabs with their totals, and the URL reflects the search, for example /explorar/venta-excavadora-caterpillar.
- I built the listing form, with photos, documents and a draft saved on the device. Every new or edited listing is reviewed by the team before it goes live, and the seller gets an email with the result.
- I added messaging between buyers and sellers, favorites, a public page for each seller and inventory import from Excel or CSV.
- I built the API as a Cloudflare Worker. The Supabase keys stay out of the browser, only routes on a closed list get through, and requests are rate limited. Photos are stored in Cloudflare R2.
- The seller's phone does not travel with the listing data. It is requested from the server when the visitor taps to see it, with an hourly limit. Sign-in has no password: a 6-digit code arrives by email.
- I extended the backend that came with the prototype with 21 migrations: listing status changes only through functions, review, messaging, emails and permissions. The database has more than 40 tables, all with RLS, and scheduled jobs with pg_cron, such as listing expiry.
- I ran a security audit of the platform in a local environment and released the fixes.

## Result

The platform is in closed beta, open only to invited people. The pre-launch page is live at tonelaje360.cl and already takes sign-ups. The project has more than 1,500 frontend tests, more than 2,000 database checks and end-to-end tests with Playwright. Next come the team panel, payments and the public opening.
