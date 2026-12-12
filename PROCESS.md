# Processo del sito — giorgiopapitto-poesia.it

Documento aggiornato il **13 dicembre 2026, ore 00:50 (Roma)**.
Descrive tutto ciò che è stato fatto sul repository `giorgio-pap/website-poetry`, chat per chat, fino allo stato che in quel momento era online.

Il sito pubblico è [https://www.giorgiopapitto-poesia.it/](https://www.giorgiopapitto-poesia.it/).
Il codice è su `main`. GitHub Pages pubblica il branch `main` dalla root. Il file `CNAME` fissa il dominio `www.giorgiopapitto-poesia.it`.

---

## Come è stato ricostruito questo documento

Sono state rilette le chat degli agenti, i commit, i branch rimasti su GitHub e le due pull request. Il 13 dicembre 2026 la home e `/pubblicazioni/` sono state ricontrollate dal vivo (HTTP 200) e confrontate con `main`.

| Fonte | Cosa contiene | Disponibile |
| --- | --- | --- |
| Chat del 16 giugno 2026, agente `bc-96c9a9fe-df07-4cf6-9894-d523ac5a76ad` | Ricostruzione del sito. Account GitHub `giorgio-p-gaia`. | La trascrizione non è leggibile da questo ambiente. Il processo è ricostruito dal branch ancora presente `cursor/poetry-website-redesign-76ad`, dal corpo della [PR #1](https://github.com/giorgio-pap/website-poetry/pull/1) e dal commit di sync su `main`. L’albero di file del tip di quel branch (`8e5b88a`) è **identico** all’albero del commit `9ba1d64` su `main`. |
| Chat del 1° dicembre 2026, agente [bc-13453f72](https://cursor.com/agents/bc-13453f72-954e-4a02-a3fb-ece91f581684) («Papitto poetry excerpt») | Estratto L’Altrove. Account `giorgio-pap`. | Trascrizione completa (169 messaggi), eventi, metadati del diff. |
| Questa chat, agente [bc-4f39ce98](https://cursor.com/agents/bc-4f39ce98-5931-45b9-b691-5e7afdd2e241) («Process markdown update») | Stesura di questo file. | In corso il 13 dicembre 2026. |
| Commit del 8 agosto 2026 | Google Analytics, fatti a mano su GitHub da `giorgio-p`. | Non c’è una chat agente collegata. |

In questo ambiente risultano solo due cloud agent sul repository: quello di dicembre e questa chat. L’agente di giugno appartiene all’account precedente e non è recuperabile da qui. Il campo `updatedAt` dell’agente di dicembre segna anche il **6 dicembre 2026, 10:48 (Roma)**, ma nella trascrizione non c’è nessun messaggio dopo le 09:29 del 1° dicembre. Quel timestamp è un aggiornamento dei metadati, non un altro turno di lavoro.

Orari: a giugno 2026 l’Italia era in ora legale (UTC+2). A dicembre è ora solare (UTC+1). Tutti gli orari sotto sono **ora di Roma**.

---

## Stato attuale (verificato sul sito live il 13 dicembre 2026)

Sito statico, solo italiano, senza framework e senza build. HTML, un CSS, un JavaScript.

Pagine vere:

- `/` — home
- `/pubblicazioni/` — libri, poesie online, poesie su riviste, traduzioni
- `/riconoscimenti/` — premi e menzioni 2019–2022

Redirect dei vecchi indirizzi del Google Sites:

- `/home-page` e `/english` → `/`
- `/directories` → `/pubblicazioni/`
- `/contatti`, `/contact`, `/contacts` → `/` (la pagina Contatti non esiste più; il redirect sta in `404.html`)
- qualsiasi altro vecchio percorso finisce su `404.html`, che prova il redirect e altrimenti mostra i link principali

Navigazione: Home, Pubblicazioni, Riconoscimenti, e il link esterno **Scienza** verso [https://www.giorgiopapitto.eu](https://www.giorgiopapitto.eu). L’email `info.giorgiopapitto [at] gmail.com` sta solo nel footer. Nel JSON-LD della home l’email è scritta per intero (`info.giorgiopapitto@gmail.com`).

Aspetto, dal CSS in `assets/css/style.css`:

- font: Space Grotesk (titoli), Inter (testo), JetBrains Mono
- carta chiara `#efeeea`, inchiostro `#14130f`, accento arancio `#ec4a25` (in scuro `#ff5a38` su fondo `#0d0c0b`)
- tema chiaro/scuro: segue `prefers-color-scheme`, si può cambiare con il bottone rotondo, la scelta resta in `localStorage` (`gp-theme`)
- le animazioni rispettano `prefers-reduced-motion`
- favicon: squircle arancio con la lettera G

Google Analytics `G-GPEPBF5BGY` è nel `<head>` di home, pubblicazioni e riconoscimenti. Non è su `404.html` né sulle pagine di redirect.

### Home, quello che si vede

- sottotitolo: «Poesia, traduzioni e pubblicazioni in rivista.»
- pulsanti: Esplora le pubblicazioni, Riconoscimenti, Scienza
- fascia «Nuovo libro»: **Le parti animali**, Taut Editori · 2026, link al catalogo Taut

La meta description della home parla ancora della raccolta del 2020: «La raccolta «Una bestia che tace» (Arcipelago Itaca, 2020)…». È un resto della prima versione. Nel corpo della pagina quel libro non è in evidenza.

### Libri

| Libro | Scheda | Link |
| --- | --- | --- |
| Le parti animali | Taut Editori · 2026 | [Taut Editori](https://www.tauteditori.it/catalogo?pgid=l0jui6d4-6b96a770-3ccc-49ad-a5d8-7feffa030670) |
| Una bestia che tace | Arcipelago Itaca · 2020 | [Arcipelago Itaca](https://arcipelagoitaca.it/collections/libri-in-uscita/products/una-bestia-che-tace) |

Niente quarta di copertina. Il 1° dicembre 2026 sono state tolte le due righe «Già 3° classificato al premio Gozzano 2020 (silloge inedita).» e «Raccolta d'esordio.». Il premio Gozzano resta nella pagina Riconoscimenti.

Non ci sono link Amazon, IBS o eBay. Il libro auto-pubblicato *Directories* non è in elenco.

### Poesie online (dalla più recente)

L’ordine è dal nuovo al vecchio. Ogni voce è un `<li class="entry">`: rivista e anno a sinistra, titoli in `.poem-list`, link in `.linkset`, eventuale nota in `.note`.

| Rivista | Anno | Testi | Nota | Link |
| --- | --- | --- | --- | --- |
| L'Altrove | 2026 | Cerotto, Figlia, Peluria | da «Le parti animali», commento critico di Daniela Leone | Leggi su L'Altrove |
| Avamposto | 2025 | Codice, Estate, Recinto | — | Leggi su Avamposto |
| Poeti oggi | 2022 | Gli alveari | — | Leggi su Poeti oggi |
| La morte per acqua | 2022 | Come foglie | con nota critica di Antonio Francesco Perozzi | Leggi online |
| Inverso — Giornale di Poesia | 2021 | Indulgenza, Fratello cerotto, Quando viene ombra | — | Leggi su Inverso |
| La presenza di Èrato | 2021 | Le ceneri profumano, Le case sfioriscono, [Rigiro il corpo e così mi reggo], [Poche cose sono da misurare], È un vento che trattiene | da «Una bestia che tace» | Leggi online |
| Le Parole e Le Cose | 2020 | Alcuni anni fa, Un ultimo sonno verbale, Genista tinctoria, Terra Madre, Le case degli altri non hanno un odore, Nel sottoscala | con nota critica di Italo Testa | Leggi online |
| Formafluens | n. 2 · 2020 | Il giro degli alberi | — | PDF |
| La Tigre di Carta | 2020 | Un anno, Un ronzio di mosche, All'infuori del nucleo, Le farfalle negli aranceti, Una lenta vertigine | — | Leggi online |
| The Scores | issue 7 · 2020 | An exemplary shipwreck (con audio della lettura) | — | Leggi su The Scores |
| Inverso — Giornale di Poesia | 2019 | Il tempo nell'addome, La costellazione del Sagittario, Le voci delle balie | — | Leggi su Inverso |
| Route Seven Review | issue 7 · 2019 | City in Bloom (for Genoa), An anthill moves the earth | — | Leggi su Route Seven |

URL di L’Altrove, quello pubblicato il 24 novembre 2026:

`https://www.laltroveappuntidipoesia.com/2026/11/24/estratto-da-le-parti-animali-di-giorgio-papitto-laltrove/`

### Poesie su riviste

- Digressioni n. 16 · 2020 — Via Provinciale
- Digressioni n. 15 · 2020 — Mortaio, Il trambusto della specie
- La Repubblica, Roma · 16.06.2020 — Per la pietra e i suoi pezzi (senza link)
- La Repubblica, Bari · 29.02.2020 — La giacca di mia madre (senza link)
- Settepagine n. 3 · 2019 — Le cose lontane, Accanto a mio fratello, Cimitero per voci nel salto

### Traduzioni

- Formafluens n. 1 · 2021 — *Wake*, di Alie Kloefkorn
- Formafluens n. 2 · 2020 — *Se avessi potuto, mi sarei chiamato caprifoglio*, di Robin Gow; *Tutto su mia madre*, di Cat Fitzpatrick

### Riconoscimenti

- **2022** — finalista al premio Poeti Oggi con *Gli alveari*; menzione di merito al premio Bologna in Lettere, sezione poesia inedita
- **2021** — selezionato tra i «Poeti di vent'anni», Premio Pordenonelegge Poesia, con *Una bestia che tace*
- **2020** — 3° classificato al premio Gozzano, silloge inedita, con *Le Parti Animali*; finalista Bologna in Lettere (silloge inedita, *Una bestia che tace*, nota di Andrea Donaera); finalista Bologna in Lettere (poesia inedita, *Il Tempo dell'Addome*, nota di Francesca del Moro)
- **2019** — segnalato al premio Bologna in Lettere, sezione poesia inedita

---

## 16 giugno 2026 — ricostruzione del sito

Partenza: il vecchio sito era un Google Sites già indicizzato. Il repository GitHub `giorgio-pap/website-poetry` esiste dal 16 giugno 2026, 13:12 (Roma). Il primo commit, `1831f91` alle 13:14 (Roma), contiene solo un `README.md` con la riga `# web2`. Autore: Cursor Agent, co-autore `giorgio-p-gaia`.

L’agente è `bc-96c9a9fe-df07-4cf6-9894-d523ac5a76ad`. Il branch di lavoro, ancora su GitHub, è `cursor/poetry-website-redesign-76ad`.

La trascrizione di quella chat non è apribile da qui. L’ordine sotto è quello dei commit, che sono tutti dello stesso pomeriggio e descrivono un solo filo di revisioni.

### Prima consegna, poi squash-merge

Quattro commit con lo stesso timestamp, **16 giugno 2026, 13:26 (Roma)**:

1. `f1493e7` — design system: CSS minimalista, JavaScript per tema e menu, favicon.
2. `27b1fcf` — pagine in italiano: home, pubblicazioni, riconoscimenti, contatti.
3. `7e348d8` — `404.html` e redirect dei vecchi URL Google Sites (`/home-page`, `/english`, `/directories`).
4. `c375468` — `robots.txt`, `sitemap.xml`, `CNAME` con `www.giorgiopapitto-poesia.it`, `.nojekyll`, README di deploy.

Subito dopo è aperta la [PR #1](https://github.com/giorgio-pap/website-poetry/pull/1), «Rebuild poetry website: modern, minimalist, Italian-only», alle 13:27 (Roma). Squash-merge alle 13:28 (Roma) nel commit `a04fa96`.

Quella prima versione, descritta nel corpo della PR e ancora visibile nel commit `a04fa96`, era questa:

- Tipografia editoriale Fraunces + Inter, fondo crema `#faf8f3`, favicon scura con «gp» corsivo e un punto rosso.
- Home con hero «Poesia / Giorgio Papitto», il libro in evidenza *Una bestia che tace* (Arcipelago Itaca, 2020) e link ad Arcipelago Itaca, Amazon, IBS, eBay.
- Tre schede: Pubblicazioni, Riconoscimenti, Contatti. Più il link Scienza.
- Blocco «In breve»: esordio 2020, riviste citate (Le Parole e Le Cose, Inverso, La Tigre di Carta, Digressioni, La Repubblica), traduzione.
- Pagina `/contatti/` con email offuscata in JavaScript.
- Tra i libri c’era anche *Directories*, auto-pubblicato nel 2021 (volumi I–V), **senza link**: il vecchio URL non aveva contenuti recuperabili. La PR lo dice esplicitamente e lascia aperta una pagina dedicata se arrivano i testi.
- Sito solo italiano. `/english` reindirizza alla home.
- SEO: description, canonical, Open Graph, JSON-LD `Person`, sitemap con quattro URL (home, pubblicazioni, riconoscimenti, contatti).
- README con i passi per GitHub Pages, i record DNS GoDaddy (CNAME `www`, quattro A, quattro AAAA) e la verifica Search Console via TXT.

La PR dice che le route rispondevano 200 da un server statico locale e che i tag HTML erano bilanciati. Non ci sono commenti sulla PR.

### Revisioni nello stesso pomeriggio, dopo il merge

Il merge ha fissato su `main` la versione delle 13:26. L’agente ha continuato sul branch. Questi commit **non** sono entrati nello squash. Sono arrivati su `main` solo con il sync delle 14:39.

| Ora (Roma) | Commit | Cosa è cambiato |
| --- | --- | --- |
| 13:53 | `f74de2c` | Nuovo aspetto: monocromo contemporaneo, grottesco + mono, layout piatto. Escono Fraunces e il fondo crema. Entrano Space Grotesk, Inter, JetBrains Mono. |
| 13:55 | `05aa58e` | Aggiunti *Le parti animali* (Taut Editori) e le poesie 2025 su Avamposto: Codice, Estate, Recinto, con «Leggi su Avamposto». |
| 13:56 | `7c5cdad` | Tolti i link Amazon, IBS ed eBay di *Una bestia che tace*, perché non disponibili. Resta Arcipelago Itaca. |
| 14:06 | `0b587bf` | Home: colore d’accento, fascia sottile per il libro, indice numerato. Tolto il blocco «In breve». |
| 14:09 | `82a492f` | Tolta la pagina Contatti. L’email resta nel footer. `/contatti` reindirizza alla home. La voce esce da nav, footer, sitemap e README. |
| 14:17 | `5af4226` | Home: pulsante Scienza, tolto l’indice duplicato, sistemato l’a capo delle note alle poesie, accento arancio sul logo e hover della nav. |
| 14:17 | `6cf39ae` | Tolta dalla home l’etichetta «Poesia contemporanea». |
| 14:21 | `5aedfa4` | Tolto *Directories* dalla sezione Libri. |
| 14:29 | `c1dddf6` | Favicon: squircle arancio con la G. |
| 14:29 | `8e5b88a` | Il pulsante del tema diventa rotondo. |

Alle **14:39 (Roma)** il commit `9ba1d64`, «Sync main with latest site version (post squash-merge of #1)», porta su `main` esattamente l’albero di `8e5b88a`. Da quel momento il sito pubblicato non ha più Contatti, *Directories*, i link ai negozi, né il look Fraunces. Il libro in evidenza in home è *Le parti animali*.

La meta description che cita ancora *Una bestia che tace* è rimasta da questa sequenza: il testo visibile della home è stato riscritto, il `<meta name="description">` no.

---

## 8 agosto 2026 — Analytics, a mano

Tre commit su GitHub, autore `giorgio-p` (`info.giorgiopapitto@gmail.com`), messaggio «Update index.html» per tutti e tre. Non risultano in una chat agente.

| Ora (Roma) | Commit | File |
| --- | --- | --- |
| 23:29 | `1f2cc07` | `index.html` |
| 23:30 | `4c73def` | `riconoscimenti/index.html` |
| 23:30 | `350f461` | `pubblicazioni/index.html` |

Ognuno aggiunge lo snippet gtag.js con id `G-GPEPBF5BGY`. Nessun altro cambiamento. `404.html` e gli stub di redirect restano senza Analytics. `main` resta su `350f461` fino al 1° dicembre.

---

## 1° dicembre 2026 — estratto L’Altrove

Chat: [Papitto poetry excerpt](https://cursor.com/agents/bc-13453f72-954e-4a02-a3fb-ece91f581684).
Branch: `cursor/add-laltrove-poesie-online-1684`.
Pull request: [#2](https://github.com/giorgio-pap/website-poetry/pull/2).

All’avvio, 09:10 (Roma), l’autenticazione MCP di Google Calendar fallisce. Il lavoro sul sito prosegue. Non ci sono workflow GitHub Actions, quindi non c’è una CI da attendere.

### Primo messaggio, 09:10 (Roma)

Testo:

> understand the structure of the website and add thisnew publiction
> https://www.laltroveappuntidipoesia.com/2026/11/24/estratto-da-le-parti-animali-di-giorgio-papitto-laltrove/
> under "poesie online"

Cosa è stato fatto:

- Trovata la sezione «Poesie online» (`#online`) in `pubblicazioni/index.html`. Letti README, home e CSS per copiare il pattern delle voci (`.entry__venue`, `.poem-list`, `.linkset`, `.note`).
- `main` era pulito, fermo a `350f461`.
- Inserita in cima a Poesie online, sopra Avamposto 2025, la voce **L'Altrove · 2026** (etichetta breve, non «L'Altrove — Appunti di poesia»).
- Tre titoli, con l’iniziale maiuscola come nel resto del sito: **Cerotto**, **Figlia**, **Peluria**. Sulla rivista sono in minuscolo.
- Link con il testo già nel formato del sito: **Leggi su L'Altrove ↗**, sullo URL indicato.
- Nota di quella prima versione: solo `da «Le parti animali»`. Nessun nome di critico.
- Home e sitemap non toccate: l’URL della pagina pubblicazioni non cambia.

Verifica locale: `python3 -m http.server 8000` e Chrome headless su `/pubblicazioni/#online`, desktop e mobile (390 px). Il primo scatto mobile è rimasto appeso una decina di minuti; Chrome è stato chiuso e rilanciato. Gli screenshot sono stati letti. In quel turno la pagina della rivista non è stata scaricata: i titoli sono stati presi dalla richiesta e dal pattern del sito.

Git:

- branch `cursor/add-laltrove-poesie-online-1684`
- commit `af80742` alle 09:22 (Roma): «Add L'Altrove extract under Poesie online.»
- push del branch
- PR #2 aperta alle 09:22 (Roma), base `main`

La risposta di quel turno dice che la voce c’è sulla PR e che i controlli sarebbero stati seguiti. `main`, e quindi il sito online, era ancora senza L’Altrove.

### Secondo messaggio, 09:25 (Roma)

Testo:

> its not there
> and it will have to say Leggi su .-- name of magazine and write somethere there is commento critico di...
> also remove these Già 3° classificato al premio Gozzano 2020 (silloge inedita). Raccolta d'esordio.
> on theright the link is enough

Diagnosi: sul branch la voce c’era già, con «Leggi su L'Altrove». `origin/main` era ancora `350f461`. GitHub Pages serve `main`, la PR non era mergiata, quindi [il sito](https://www.giorgiopapitto-poesia.it/pubblicazioni/) mostrava ancora Avamposto come prima voce.

Il nome del critico non è firmato sulla pagina di L’Altrove. Controlli fatti in quel turno: HTML della pagina (niente «commento» o «critico», byline vuota), API WordPress (autore `wp_9628989`, schema a nome della rivista), pagina «Chi siamo» e ricerca. Daniela Leone risulta fondatrice/direttrice. È nominata anche Dalila Iannitto come altra voce redazionale. Attribuire la nota a una persona sola è una scelta incerta. È stato usato **Daniela Leone**, con la richiesta esplicita di correggere il nome se era sbagliato.

Le altre note del sito usano la formula «con nota critica di …». Qui è stata seguita la formula chiesta nel messaggio: «commento critico di …». Una nota sola, non due righe.

Modifiche, sempre solo `pubblicazioni/index.html`:

1. L’Altrove: nota aggiornata a `da «Le parti animali», commento critico di Daniela Leone`. Titoli e link invariati.
2. *Le parti animali*: tolta la riga sul 3° posto al Gozzano. Resta il link Taut Editori.
3. *Una bestia che tace*: tolta «Raccolta d'esordio.». Resta il link Arcipelago Itaca.

Verifica locale di nuovo con Chrome headless, anche sul tema scuro, sulle ancore `#libri` e `#online`. Poi:

- commit `2dcebf1` alle 09:28 (Roma): «Name the L'Altrove critic and drop the book blurbs.»
- push del branch
- **push diretto di `HEAD` su `main`**, perché da quella sessione non c’era un comando di merge (il CLI `gh` è in sola lettura e lo strumento delle PR non mergia). `main` diventa `2dcebf1`. La PR #2 si chiude da sola.

Poi il controllo di GitHub Pages: build su `2dcebf1`, stato `building`, attesa, poi `built` verso le 09:29 (Roma). Un curl della pagina pubblicazioni, con cache buster, ha trovato L’Altrove, il link, Daniela Leone, i tre titoli e i due link editoriali, e non ha trovato le due frasi tolte.

La risposta delle 09:29 spiega che la prima modifica era solo sul branch, descrive lo stato finale e chiede il nome giusto se Daniela Leone non è la critica. Consiglia un refresh forzato della pagina.

### Notifica di merge, 09:29 (Roma)

GitHub segnala la PR #2 mergiata. Il campo `merged_at` è 08:28:42 UTC, cioè **09:28 (Roma)**; il merge commit è `2dcebf1`. Nessun altro codice. L’agente chiude: la PR è mergiata e la pagina è online.

Ultimo messaggio della trascrizione: **1° dicembre 2026, 09:29:35 (Roma)**. Nessun turno successivo. Il nome della critica non è stato corretto in chat.

Il 13 dicembre 2026 la pagina live contiene ancora «commento critico di Daniela Leone» e non contiene le due frasi tolte dai libri.

---

## Storia di `main`, in ordine

| Quando (Roma) | Commit | Chi | Effetto sul sito pubblicato |
| --- | --- | --- | --- |
| 16 giu 2026, 13:14 | `1831f91` | Cursor Agent, con `giorgio-p-gaia` | README `# web2` |
| 16 giu 2026, 13:28 | `a04fa96` | squash della PR #1 | Prima versione: Fraunces, Contatti, *Directories*, *Una bestia che tace* in evidenza, link Amazon/IBS/eBay |
| 16 giu 2026, 14:39 | `9ba1d64` | Cursor Agent, sync del branch | Versione che resta: look attuale, *Le parti animali* in home, Avamposto 2025, niente Contatti, niente Directories, niente link ai negozi |
| 8 ago 2026, 23:29–23:30 | `1f2cc07`, `4c73def`, `350f461` | `giorgio-p` su GitHub | Analytics sulle tre pagine |
| 1 dic 2026, 09:22 | `af80742` | Cursor Agent, con `giorgio-p` | L’Altrove in cima a Poesie online (prima solo sul branch, poi incluso nel push su `main`) |
| 1 dic 2026, 09:28 | `2dcebf1` | Cursor Agent, con `giorgio-p` | Nome di Daniela Leone; tolte le due righe sotto i libri. È `HEAD` di `main` |

I commit singoli del 16 giugno dopo le 13:26 stanno sul branch `cursor/poetry-website-redesign-76ad`, non come commit distinti di `main`. Il loro contenuto c’è, schiacciato dentro `9ba1d64`.

---

## Come si aggiorna una pubblicazione

File: `pubblicazioni/index.html`. La sezione Poesie online è `<section id="online">`. Le voci nuove vanno in cima al `<ul>`, sopra la precedente più recente.

Modello usato per L’Altrove:

- a sinistra, `.entry__venue`: nome della rivista e anno
- a destra, `.poem-list`: un `<li>` per titolo
- `.linkset`: un solo link «Leggi su [nome rivista] ↗»
- `.note`: provenienza del testo e, se serve, «commento critico di [nome]»

Per un premio nuovo: `riconoscimenti/index.html`, dentro il `.year-block` dell’anno, oppure un blocco anno nuovo in cima.

Per i colori: variabili in cima a `assets/css/style.css` (`:root` e `:root[data-theme="dark"]`).

Anteprima:

```bash
python3 -m http.server 8000
```

Poi `http://localhost:8000`. I link assoluti `/...` funzionano con un server; aprirli con `file://` no.

Pubblicazione: push su `main`. GitHub Pages ricostruisce da solo. Non ci sono GitHub Actions. Dopo il push conviene aspettare che la build Pages passi a `built` e ricaricare la pagina senza cache.

DNS, già documentato nel README: CNAME `www` verso `giorgio-pap.github.io`, e i quattro record A di GitHub Pages sull’apex. In GitHub Pages il custom domain è `www.giorgiopapitto-poesia.it`, con HTTPS forzato dopo la propagazione. Search Console: proprietà del dominio e sitemap `https://www.giorgiopapitto-poesia.it/sitemap.xml`.

---

## Punti lasciati aperti

Questi non sono stati chiusi da nessuna chat successiva.

1. **Il nome sulla nota di L’Altrove.** «Daniela Leone» è la scelta del 1° dicembre, non una firma letta sulla pagina. Sulla rivista la nota è anonima. Se il nome è un altro, va sostituita solo la frase `commento critico di Daniela Leone` in `pubblicazioni/index.html`. Il 13 dicembre 2026 il sito live ha ancora quel nome.
2. **Meta description della home.** Cita *Una bestia che tace* (2020). Il libro mostrato in pagina è *Le parti animali* (2026).
3. ***Directories*.** Tolto il 16 giugno perché auto-pubblicato e perché il vecchio link non aveva testi. Una pagina dedicata era stata offerta nella PR #1 se arrivano i volumi. Non è stata chiesta dopo.
4. **`theme-color`.** Il meta tag e `main.js` impostano `#ffffff` / `#0a0a0a`. Lo sfondo reale del CSS è `#efeeea` / `#0d0c0b`. La barra del browser non coincide col fondo.
5. **Analytics.** Presente su home, pubblicazioni e riconoscimenti. Assente sulla 404.
6. **Nessuna CI.** Un push su `main` non ha test automatici. L’unico controllo fatto in dicembre è stato il server locale, gli screenshot e il curl della pagina pubblicata.
