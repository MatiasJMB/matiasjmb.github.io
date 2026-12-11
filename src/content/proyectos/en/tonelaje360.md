---
titulo: "Tonelaje360 · Heavy equipment marketplace"
resumen: "Heavy equipment marketplace with server-side search, listing pages and sign-in by emailed code."
tipo: "cliente"
cliente: "Tonelaje360"
rol: "Full stack developer"
periodo: "Dec 2026 – present"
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

- I started from the prototype and rewrote the frontend with React 19, strict TypeScript and Vite. It is split by domain (sign-in, catalog, listings, search, account), and an ESLint rule makes sure only the data access layer talks to Supabase.
- Search runs on the server: a Postgres function filters, sorts and paginates 24 listings at a time. There are Sale, Rent and Service tabs with their totals, filters by category, brand, region, year and price, and the URL reflects the search, for example /explorar/venta-excavadora-caterpillar.
- On the listing page the seller's phone does not travel with the data. It is requested from the server when the visitor taps to see it, with an hourly request limit (15 without a session, 40 with one).
- Sign-in has no password. A 6-digit code arrives by email, sent with Resend from the site's own domain, and expires after 10 minutes.
- I adjusted the backend that came with the prototype with five new migrations (0011 to 0015): listing status changes only through functions, paginated search, indexes and permissions. One of the fixes closes a moderation bypass: a suspended listing could become active again by going through deleted. The database has 40 tables, all with RLS, 6 Edge Functions and 6 scheduled jobs with pg_cron, such as the email to administrators and listing expiry.
- I deployed the frontend on AWS Amplify, with DNS on Cloudflare and the backend on Supabase. tonelaje360.cl redirects to tonelaje.cl.

## Result

The site is at tonelaje.cl and for now shows a maintenance page while I prepare the launch. Behind it are the search, the listing pages and code sign-in, covered by more than 500 frontend unit tests, more than 1,000 database tests and end-to-end tests with Playwright. Next come posting listings, messaging and payments.
