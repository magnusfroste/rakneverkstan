# Räkneverkstan

Träna ekvationslösning i sex nivåer med ledtrådar och hela lösningen steg för steg. För åk 7–9.

![Räkneverkstan](public/kort.png)

**Spela:** https://rakneverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/rakneverkstan](https://www.skolappar.org/app/rakneverkstan) · öppen källkod (MIT)

## Om appen

Räkneverkstan tränar ekvationslösning för åk 7–9 i sex nivåer, från x + a = b upp till parenteser, bråk och x². Varje nivå genererar nya uppgifter, så det finns alltid mer att öva på.

Kör fast? Tryck på Ledtråd för första steget, eller Visa steg för hela den numrerade lösningen. Du svarar med appens eget tangentbord eller det fysiska tangentbordet – bråk som 12/3 och negativa svar godkänns.

Efter varje omgång på tio uppgifter ser du resultat per nivå och din bästa svit. Framstegen sparas lokalt i webbläsaren.

Gratis, ingen inloggning, inga kakor, ingen spårning. Fungerar på iPad, dator och mobil.

## Läroplanen

Räkneverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Algebra:** Metoder för att lösa linjära ekvationer och enkla andragradsekvationer. (MA.7-9.2.3)

## Om Skolappar

Räkneverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Räkneverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Nivåer

| Nivå | Ekvationstyp | Exempel |
| --- | --- | --- |
| 1 | x + a = b | x + 7 = 12 |
| 2 | ax = b | 4x = 28 |
| 3 | ax + b = c | 3x + 4 = 19 |
| 4 | ax + b = cx + d | 5x + 2 = 2x + 14 |
| 5 | a(x + b) = c | 3(x + 2) = 18 |
| 6 | x² = a och bråk, till exempel 2x/3 = 4 | x² = 49 |

Uppgifterna slumpas fram i koden (ingen databas). Varje uppgift byggs baklänges
från ett heltaligt svar, så svaret går alltid att räkna ut exakt. Eleven svarar
med appens eget siffertangentbord eller med vanligt tangentbord, och svar som
`12/3`, `4,5` eller `x = 4` godkänns.

## Så fungerar en omgång

1. Välj nivå på startsidan. Korten visar antal rätt, antal försök och bästa svit
   per nivå (sparas i `localStorage` under nyckeln `rakneverkstan-v1`).
2. Svara på tio uppgifter. Efter varje svar visas rätt eller fel.
3. Vid fel: **Visa steg** visar lösningen steg för steg, **Försök igen** ger en
   ny chans. **Ledtråd** ger första steget utan att avslöja svaret.
4. Efter tio uppgifter visas resultat med antal rätt och hur det gick per nivå.

## Bygga och köra

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # bygger till dist/
npm run preview    # förhandsgranskar bygget
```

Kontrollera uppgiftsgeneratorn (2400 uppgifter, alla svar och steg räknas om):

```bash
npm run test:generator
```

Dockerfilen bygger med Node 22.

## Teknik

React 19 + TypeScript + Vite + Tailwind. Typsnittet Fredoka ligger i appen (`public/fonts/`). Inga typsnitt hämtas utifrån.
Inga externa anrop, inga kakor, ingen analys.

```
src/App.tsx                 vyer: nivåval, omgång, resultat
src/components/Practice.tsx uppgiftsskärmen med tangentbord och steg
src/components/Keypad.tsx   eget siffertangentbord
src/components/MathLine.tsx ekvationsrader med staplade bråk
src/lib/equations.ts        generator, lösare och steg-för-steg-text
src/lib/stats.ts            statistik i localStorage
scripts/check-equations.ts  egenkontroll av generatorn
```

## Docker

```bash
docker build -t rakneverkstan .
docker run --rm -p 8080:8080 rakneverkstan
```

`Dockerfile` bygger appen och serverar `dist/` med nginx på port 8080 (`deploy/nginx.conf`).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
