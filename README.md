# Customer Journey 2027

Interactieve versie van de Mr Boost Customer Journey 2027 poster. Scroll de route af en vink taken af per wereldje: marketing, sales, opdracht, after-sales en finance.

Statische site (één `index.html` met de illustraties in `img/`), gebouwd met GSAP, ScrollTrigger en Lenis via CDN.

Lokaal bekijken: open `index.html` of draai `python3 -m http.server` in deze map.

Vinkjes worden live gesynct via Supabase (project `boostjourney27`, tabel `tasks`): afvinken op het ene apparaat staat binnen een seconde op elk ander apparaat. Binnen claude.ai valt de pagina terug op de Claude-opslag.
