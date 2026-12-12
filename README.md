# Glosboken

Glosboken is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://glosboken.skolappar.org** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/glosboken

> Kostnadsfritt glosprogram för skolan: klistra in veckans glosor eller ladda upp en CSV-fil, och träna med repetition som anpassar sig efter vad du redan kan. Egna listor, skrivtest och delningslänk för klassen – utan konto och utan spårning.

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

Kostnadsfritt glosprogram för skolan: klistra in veckans glosor eller ladda upp en CSV-fil, och träna med repetition som anpassar sig efter vad du redan kan. Egna listor, skrivtest och delningslänk för klassen – utan konto och utan spårning.

![Glosboken](public/kort.png)

**Spela:** https://glosboken.skolappar.org · **På Skolappar:** [skolappar.org/app/glosboken](https://www.skolappar.org/app/glosboken) · öppen källkod (MIT)

## Om appen

Glosboken är ett öppet, kontofritt glosprogram byggt för svenska skolor. Du klistrar in glosorna (en per rad) eller laddar upp en CSV/TSV-fil, och appen bygger ett repetetionsprogram enligt Leitner-metoden: kort du kan flyttas längre fram, kort du missade dyker upp snabbare.

Funtionalitet:
- Träna: visar en glosa, du pekar på svaret och svarar „Kunde“/„Kunde inte“.
- Skrivtest: du skriver svaret själv, appen rättar mot alla giltiga svar.
- Egna listor: namnge efter t.ex. „Engelska vecka 12“, redigera kort när som helst.
- Dela: en delningslänk som klassen kan öppna och spara till.
- Exports till CSV.

Inga kakor, ingen inloggning, ingen spårning. Allt sparas lokalt på enheten.

## Läroplanen

Glosboken följer Lgr22 och tränar det här centrala innehållet:

- **Engelska, åk 4–6 – Lyssna och läsa – reception:** Språkliga företeelser, däribland uttal, ord och fasta språkliga uttryck, grammatiska strukturer samt stavning, i det språk eleverna möter. (EN.4-6.2.8)

## Om Skolappar

Glosboken är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Glosboken körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Klistra in en ordlista**, en glosa per rad. Tabb, semikolon, `|`, komma eller
  `–`/`=`/`:` mellan glosa och svar fungerar. Rader som börjar med `#` hoppas över. Du kan
  också läsa in en `.csv`-, `.tsv`- eller `.txt`-fil.
- **Skapa och redigera listor** för hand: lägg till, ändra och ta bort kort, byt namn och ämne.
- **Träna med kort**: tryck för att se svaret och välj *Kunde* eller *Kunde inte*. Tangentbord:
  mellanslag visar svaret, 1/← och 2/→ svarar, Esc avslutar.
- **Repetition i boxar** (Leitner, sex boxar): rätt svar flyttar kortet en box upp och nästa
  repetition kommer efter 1, 3, 7, 16 eller 35 dagar. Fel svar skickar tillbaka kortet till
  första boxen och det kommer igen om tio minuter.
- **Skrivtest** med upp till 20 slumpade kort: skriv svaret och få rätt/fel med facit på slutet.
  Stora/små bokstäver och skiljetecken spelar ingen roll, och ett kort kan ha flera godkända
  svar åtskilda med `/` eller `;`.
- **Statistik per lista**: antal kort, säkra kort (box 4 och uppåt) och andel rätt.
- **Dela en lista** med en länk som kopieras till urklipp. Hela listan ligger i länkens
  `#`-del, så den som öppnar länken kan förhandsgranska och spara den.
- **Ladda ner listan som CSV.**

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Dockerfilen bygger med Node 22.

## Docker

```bash
docker build -t glosboken .
docker run --rm -p 8080:8080 glosboken
```

Bygget serveras av nginx på port 8080 med `deploy/nginx.conf`.

## Integritet

- Ingen spårning, inga kakor, ingen analys, inget konto.
- Inga anrop till externa servrar. Typsnittet Fredoka ligger i appen (`public/fonts/`).
  Inga typsnitt hämtas utifrån.
- Listorna och dina resultat sparas bara i `localStorage` under nyckeln `glosboken-v1`.
  Rensa webbläsardata så är det borta.
- En delningslänk innehåller hela listan i adressens `#`-del. Den delen skickas inte till
  servern, men alla som får länken kan läsa listan.

## Struktur

```
src/App.tsx         vyer: start, lista, träning, skrivtest, redigering, import, delad lista
src/lib/srs.ts      kort, Leitner-boxar, rättning och localStorage (glosboken-v1)
src/lib/share.ts    tolkning av inklistrad text, CSV-export och delningslänkar
src/styles.css      stil och typsnitt
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
