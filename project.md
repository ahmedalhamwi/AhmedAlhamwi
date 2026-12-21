# Project: Portfolio-website Ahmed Alhamwi

> Laatst bijgewerkt: 21-12-2026 · Stand van de repo: `main` na PR #1 (projecten 7–18, redesign)

## 1. Projectbeschrijving

Een persoonlijke portfolio-website die mij (Ahmed Alhamwi, derdejaars ICT Software Development
bij ROC Mondriaan, stagiair bij Worldstream B.V.) presenteert aan recruiters, stagebedrijven en
opdrachtgevers. De site laat zien wie ik ben, wat ik kan en vooral wat ik gebouwd heb.

**Doel:** een recruiter moet binnen een minuut zien welke technieken ik beheers, welke projecten
ik heb gemaakt en hoe hij of zij contact met mij opneemt.

**Doelgroep:** recruiters, stagebegeleiders, potentiële opdrachtgevers (freelance), docenten.

**Taal van de site:** Engels.

## 2. Techniek

| Onderdeel | Keuze |
|---|---|
| Opbouw | Statische HTML-pagina's (geen build-stap) |
| Styling | Bootstrap 5.3.6 (CDN), Bootstrap Icons 1.11.3, `css/style.css` + `css/enhance.css` (redesign) |
| Lettertypes | Inter en Space Grotesk (Google Fonts) |
| JavaScript | `js/main.js` (thema-knop, formuliervalidatie), `js/motion.js` (animaties) |
| Hosting | Niet vastgelegd in de repo; nog na te gaan of `main` automatisch live gaat |

## 3. Inhoud (structuur van de site)

### Homepagina (`index.html`)
1. **Hero** – naam, typende rol-titels, foto, knoppen naar projecten en contact, LinkedIn.
2. **About Me** – korte introductie, beschikbaarheid voor stage en freelance werk.
3. **My Strengths** – Creative Thinker, Team Player, Perseverance, Adaptability.
4. **Experience** – Worldstream B.V. (stage, sinds 07-09-2026), ROC Mondriaan, Lidl (4+ jaar),
   Albert Heijn, HAVO Informatica.
5. **Technical Skills** – 20 skill-kaarten: HTML5, CSS3, JavaScript, Bootstrap, PHP 8, MySQL,
   Unity, C#, React, Tailwind, Symfony, Next.js, TypeScript, Python, PostgreSQL, Prisma,
   Supabase, Docker, Git, AI Harness Development. "Most used right now": Next.js, React,
   TypeScript, Tailwind.
6. **Additional Experience** – werkervaring buiten IT (Lidl, Albert Heijn).
7. **Projects** – 18 projectkaarten met tech-badges, korte omschrijving en "View Details".
8. **Contact** – e-mail, LinkedIn, Instagram, locatie, contactformulier.
9. **Footer** – navigatie, LinkedIn, © 2026.

### Detailpagina's (`projects/project1.html` t/m `project18.html`)
Per project: beschrijving, mijn rol, gebruikte technieken, features, en waar mogelijk een
GitHub-knop of een speelbare versie.

### Oude schoolprojecten in de repo
- `st-sd-project-p01-hogerlager-AhmedAlhamwi/` – speelbare Higher-Lower (project 1)
- `st-sd-p02-project-build-a-game-de-experts2/` – speelbaar game-eiland (project 2)
- `sd24-pofo-p03-portfolio-AhmedAlhamwi/` – oude portfolio (project 5)

## 4. Features

- Responsive layout (Bootstrap grid), mobiel en desktop.
- Donker/licht thema-knop.
- Motion-laag (`motion.js`): navbar die solide wordt bij scrollen, scroll-voortgangsbalk,
  bewegende kleurvlakken in de hero, naam die letter voor letter verschijnt, typende rol-titels,
  grids die één voor één inschuiven, tellers die optellen, projectkaarten die kantelen met een
  spotlight, knoppen en foto die de cursor volgen, terug-naar-boven-knop.
- Toegankelijkheid: alle animaties staan uit bij `prefers-reduced-motion`; de volledige naam
  staat in `aria-label` zodat schermlezers hem normaal voorlezen.
- Contactformulier met validatie van naam, e-mail en bericht.
- Projectkaarten met tech-badges en een eigen detailpagina per project.
- Privé-projecten tonen geen GitHub-knop maar de tekst dat code op aanvraag te zien is.

## 5. Scope (bijgewerkt)

### Binnen scope
- Alle projecten die ik bouw, op school, in teamverband en privé, krijgen een kaart en een
  detailpagina. **Stand nu: 18 projecten.** Nieuwe projecten krijgen nummer 19 en hoger, met
  dezelfde kaart- en detailpagina-opmaak.
- Over mij, ervaring en skills actueel houden (stage, werk, wat ik nu het meest gebruik).
- Eén consistente stijl (redesign met `enhance.css` en `motion.js`) op alle pagina's.

### Buiten scope
- Een backend of database voor de site zelf (de site blijft statisch).
- Overstap naar een framework zoals Next.js (mogelijk later, aparte beslissing).
- Broncode van privé-projecten openbaar maken.
- Zakelijke site voor THE-ALFA-WOLF-WARE (apart traject).

## 6. Content-overzicht projecten (bijgewerkt)

**Toegang:** *Speelbaar* = draait in deze repo · *GitHub* = knop naar school-repo
(ROCMondriaanTIN) · *Op aanvraag* = privé-repo, geen GitHub-knop.

| # | Project | Type | Technieken | Toegang |
|---|---|---|---|---|
| 1 | Higher-Lower Game | Solo, school | HTML5, CSS3, JavaScript | Speelbaar |
| 2 | Build a New Game (game-eiland + schaken) | Team, school | HTML5, CSS3, JavaScript | Speelbaar |
| 3 | Review Your Experience | Team, school | PHP 8, MySQL, Bootstrap 5, PDO, Scrum | GitHub |
| 4 | The Shadow Monarch's Quest | Team, school | Unity, C#, Scrum | GitHub |
| 5 | Portfolio Website (oude versie) | Solo, school | HTML5, CSS3, Bootstrap 5, JavaScript | Speelbaar |
| 6 | Budget Buddy – Eclipse Sovereigns | Team, school | Symfony 7, PHP 8.2, Doctrine, Twig, MySQL | GitHub |
| 7 | Alfa Ware GameShop | Privé | Next.js 16, React 19, TypeScript, PostgreSQL, Drizzle | Op aanvraag |
| 8 | Rise to Monarch – Chess Academy | Privé | Next.js 16, React 19, TypeScript, Supabase, Stockfish WASM | Op aanvraag |
| 9 | The Wolf Monarch AI | Privé | Goose, Rust, Python, MCP, Ollama | Op aanvraag |
| 10 | The Lone Wolf's Shadows | Privé | Python, FastAPI, React 19, Tauri 2, Ollama | Op aanvraag |
| 11 | AniTrack | Privé | Symfony 7.4, PHP 8.2, Doctrine, JWT, Twig | Op aanvraag |
| 12 | Floppy Tilt Bird | Privé | JavaScript (ES Modules), Canvas, PWA, DeviceOrientation | Op aanvraag |
| 13 | GeoCache PWA | Privé | JavaScript, PWA, Geolocation API, Service Worker | Op aanvraag |
| 14 | Escape Room – Multi-Room Vault | Privé | HTML5, CSS3, JavaScript, PWA | Op aanvraag |
| 15 | Snake Game | Privé | HTML5, CSS3, JavaScript, Canvas | Op aanvraag |
| 16 | Bowling League Manager – The Strike Group | Team, school | Next.js 16, React 19, TypeScript, Prisma 7, Auth.js v5 | GitHub |
| 17 | GameHub – NextGen Developers | Team, school | Next.js 16, React 19, TypeScript, Prisma 7, NextAuth | GitHub |
| 18 | SDG Dashboard – Abyss Chaos Group | Team, school | Next.js 14, React 18, TypeScript, Prisma, MySQL | GitHub |

### Nieuw project toevoegen (werkwijze)
1. Lees eerst de code van het project; schrijf alleen claims die de code bevestigt.
2. Kopieer de kaart-markup in `index.html#projects` en geef het volgende nummer (19, 20, …).
3. Maak `projects/projectN.html` op basis van een bestaande detailpagina.
4. Schoolrepo onder ROCMondriaanTIN: GitHub-knop. Privé-repo: tekst "op aanvraag".
5. Voeg nieuwe technieken toe aan Technical Skills als ze nog ontbreken.
6. Werk de tabel hierboven en de teller in sectie 5 bij.

## 7. Taken

### Afgerond
- [x] Projecten 7–15 (privé) toegevoegd met kaart en detailpagina.
- [x] Projecten 16–18 (teamprojecten) toegevoegd met GitHub-knop.
- [x] Redesign met motion-laag en reduced-motion-ondersteuning.
- [x] About Me, Experience (stage Worldstream, Lidl 4+ jaar) en 20 skill-kaarten bijgewerkt.
- [x] LinkedIn in navigatie, hero, contact en footer; © 2026.

### Open
- [ ] **Contactformulier echt laten versturen.** Nu valideert `js/main.js` alleen en toont
      daarna een bedankmelding; er wordt niets verzonden. Kies een dienst (bijv. Formspree of
      een `mailto:`-fallback).
- [ ] **Budget Buddy (project 6) controleren.** De pagina noemt 9 controllers / 6 entities /
      een Dashboard-stub; de lokale kopie heeft 11 / 7 en geen DashboardController. Afspraak:
      aanhouden wat GitHub toont; die repo was vanuit de cloud niet leesbaar.
- [ ] Nagaan of `main` automatisch op de live site komt (hosting/deploy vastleggen in sectie 2).
- [ ] Testen in Safari en op een echte telefoon.
- [ ] Grote afbeeldingen verkleinen (o.a. `selfie-Ahmed.jpg` 5,1 MB,
      `Madara-Uchiha-TraditionalArt.jpeg` 3,8 MB) voor snellere laadtijd.
- [ ] Nieuwe projecten toevoegen als nummer 19+ volgens de werkwijze in sectie 6.
