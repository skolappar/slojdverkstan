# Slöjdverkstan – välj rätt verktyg och material

Slöjdverkstan – välj rätt verktyg och material is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://slojdverkstan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/slojdverkstan

> Välj verktyget som hör till uppgiften och materialet som håller. 15 uppgifter i tre nivåer: verktygen och hur de används säkert, materialens egenskaper och ursprung, och resurshushållning genom att laga och återbruka. Slöjd åk 4–6.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Välj verktyget som hör till uppgiften och materialet som håller. 15 uppgifter i tre nivåer: verktygen och hur de används säkert, materialens egenskaper och ursprung, och resurshushållning genom att laga och återbruka. Slöjd åk 4–6.

![Slöjdverkstan – välj rätt verktyg och material](public/kort.png)

**Spela:** https://slojdverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/slojdverkstan](https://www.skolappar.org/app/slojdverkstan) · öppen källkod (MIT)

## Om appen

Slöjdverkstan är en arbetsbänk i tre nivåer. Varje uppgift visar en ritad scen – en bräda med en spik, ett tyg med brusten söm, en hylla med böcker, en aluminiumburk – och tre stora svarskort. Ett tryck ger svaret och en förklaring som säger varför, och samma mening läses upp.

Nivå 1 Verktyget: hammare till spiken, fogsvans till brädan, tygsax till tyget, synål till sömmen, skruvmejsel till skruven – och hur varje verktyg hålls och används säkert.

Nivå 2 Materialet: trä till hyllan som bär böcker, ull till vanten i kyla, bomull till handduken som suger, metall till armbandet som ska vara tunt men hållfast, linne till skjortan i sommarvärme. Fokus är materials egenskaper och användningsområden.

Nivå 3 Säkert och hållbart: bomullens vatten och transporter, teakens tropiska regnskog, varför aluminium återvinns med en femtedel av energin, att laga en tröja i stället för att köpa ny, och var handen ska vara när man sågar en list.

Stjärna får den som svarar rätt på första försöket. Ett fel kostar ingenting: efter två fel pulserar rätt kort och förklaringen kommer. Alla bilder är ritade i kod, ingen bildfil laddas, inga länkar ut, ingen inloggning. Röst: OmniVoice (CC BY-NC). Källor: kursplanen i slöjd (Lgr22) och återvinningsbranschens energisiffra för aluminium, som anges i appen.

## Läroplanen

Slöjdverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Slöjd, åk 4–6 – Slöjdens material, verktyg och hantverkstekniker:** Metall, textil, trä och andra material. Materialens egenskaper, användningsområden och kombinationsmöjligheter med varandra. (SL.4-6.1.1)
- **Slöjd, åk 4–6 – Slöjdens material, verktyg och hantverkstekniker:** Verktyg, redskap och maskiner, hur de benämns och hur de används på ett säkert och ändamålsenligt sätt. (SL.4-6.1.2)
- **Slöjd, åk 4–6 – Slöjdens uttryck och betydelse för hållbar utveckling:** Resurshushållning genom återbruk av material. (SL.4-6.3.4)

## Om Skolappar

Slöjdverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Slöjdverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Varför den finns

Katalogen hade 0 appar i slöjd – hela ämnet saknades, trots att slöjd har 20 kunskapskrav i Lgr22.
Slöjd är dessutom ett ämne där barn möter verktyg och material varje vecka, men sällan får träna
på att välja rätt och förstå varför.

## Nivåer

1. **Verktyget** – hammare, fogsvans, tygsax, synål, skruvmejsel: vilket hör till uppgiften och hur
   det används säkert.
2. **Materialet** – trä, ull, bomull, metall, linne: egenskaper och användningsområden.
3. **Säkert och hållbart** – bomullens vatten och transporter, teakens regnskog, aluminiumets
   återvinning, att laga i stället för att köpa nytt, och var handen ska vara när man sågar.

## Bygg och testa lokalt

```bash
python3 mp3.py          # röstfiler (kräver SHIPHOLM_API_KEY i miljön)
python3 gor_ikon.py     # ikoner och og-bild
node verify.cjs         # data, fakta, röst, kodkrav
cd public && python3 -m http.server 8124   # http://127.0.0.1:8124/
```

## Filer

- `public/data.js` – nivåer och 15 uppgifter (den enda sanningen för text och röst)
- `public/app.js` – spel, HUD och de 15 SVG-scenerna (`SCENER`)
- `public/ljud/` – mp3 + `lines.js` (text → fil) + `rosten.js` (uppspelning, en röst i taget)
- `mp3.py` – läser data.js och spelar in varje mening appen säger
- `verify.cjs` – data, fakta, rösttäckning, inga länkar ut, ingen talsyntes

Röst: OmniVoice (omni) · CC BY-NC. Inga uppgifter om barn sparas, inget skickas vidare.

## Publicering

Push till `main` bygger appen på Shipholm. Ingen `rebuild_app` behövs.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
