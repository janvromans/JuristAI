# JuristAI — Juridische hulp voor MKB-ondernemers

> Juridische vragen beantwoorden, contracten checken en incassobrieven opstellen — in gewone taal, zonder advocaatkosten.

---

## Wat is JuristAI?

JuristAI is een AI-gedreven webapplicatie voor Nederlandse MKB-ondernemers. Ondernemers kunnen:

- **Juridische vragen stellen** over Nederlands recht
- **Contracten laten checken** op risico's en gevaarlijke clausules
- **Incassobrieven opstellen** die juridisch waterdicht zijn
- **Arbeidsrecht vragen** beantwoorden (ontslag, ziekmelding, PIP)
- **AVG / privacy vragen** oplossen

De tool gebruikt de Claude API (Anthropic) als AI-engine en geeft antwoorden in gewone, begrijpelijke taal.

---

## Demo

Open `juristai.html` direct in je browser — geen installatie nodig.

---

## Technische stack

| Onderdeel | Technologie |
|-----------|-------------|
| Frontend | Vanilla HTML/CSS/JS |
| AI engine | Claude API (Anthropic) |
| Hosting | Vercel / GitHub Pages |
| Betalingen (roadmap) | Stripe |
| Auth (roadmap) | Supabase |

---

## Lokaal draaien

```bash
# Clone de repo
git clone https://github.com/jouwgebruikersnaam/juristai.git
cd juristai

# Open in browser
open juristai.html
```

> De app werkt direct in de browser. Geen build-stap nodig.

---

## Roadmap

- [x] MVP — 5 juridische tools
- [ ] Gebruikersaccounts (Supabase Auth)
- [ ] Abonnementen via Stripe (€29/mnd Starter, €79/mnd Pro)
- [ ] Documentupload (PDF contracten analyseren)
- [ ] Gespreksgeschiedenis opslaan
- [ ] Next.js migratie voor betere SEO

---

## Pricing model

| Plan | Prijs | Gebruik |
|------|-------|---------|
| Gratis | €0/mnd | 3 vragen per maand |
| Starter | €29/mnd | Onbeperkt gebruik |
| Pro | €79/mnd | Team + API-toegang |

---

## Disclaimer

JuristAI biedt **geen juridisch advies**. De antwoorden zijn informatief van aard en gebaseerd op Nederlands recht. Raadpleeg bij complexe of hoge-risico situaties altijd een advocaat.

---

## Licentie

MIT — vrij te gebruiken en aan te passen.
