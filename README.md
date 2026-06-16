# Giorgio Papitto — Poesia

Sito statico, minimalista e leggibile dedicato alla poesia di Giorgio Papitto:
libri, pubblicazioni online e su rivista, traduzioni e riconoscimenti.

Costruito senza framework né build step: solo HTML, CSS e un piccolo file JavaScript.
Si può aprire localmente e pubblicare ovunque (è pensato per **GitHub Pages**).

## Struttura

```
.
├── index.html              Home
├── pubblicazioni/          Libri, poesie online, riviste, traduzioni
├── riconoscimenti/         Premi e menzioni
├── contatti/               Contatti (email anti-spam via JS)
├── 404.html                Pagina di errore + redirect dei vecchi link Google
├── home-page/              Redirect dal vecchio URL  → /
├── english/                Redirect dal vecchio URL  → /  (sito ora solo in italiano)
├── directories/            Redirect dal vecchio URL  → /pubblicazioni/
├── assets/
│   ├── css/style.css       Design system (tipografia, temi chiaro/scuro, layout)
│   ├── js/main.js          Tema, menu mobile, animazioni allo scroll
│   └── favicon.svg
├── robots.txt              Per i motori di ricerca
├── sitemap.xml             Mappa del sito (Google Search Console)
├── CNAME                   Dominio personalizzato per GitHub Pages
└── .nojekyll               Disattiva l'elaborazione Jekyll su GitHub Pages
```

## Anteprima locale

Qualsiasi server statico va bene, ad esempio:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

(Aprire i file con `file://` funziona, ma un server locale rende corretti i link assoluti `/...`.)

## Modificare i contenuti

- **Pubblicazioni:** `pubblicazioni/index.html`. Ogni voce è un `<li class="entry">`
  con rivista/anno a sinistra e titoli (`.poem-list`) e link (`.linkset`) a destra.
- **Riconoscimenti:** `riconoscimenti/index.html`, organizzati per anno (`.year-block`).
- **Colori e font:** variabili in cima a `assets/css/style.css` (`:root`).

## Pubblicazione su GitHub Pages

1. Crea un repository su GitHub e fai push di questo codice sul branch `main`.
2. **Settings → Pages → Build and deployment**: source = *Deploy from a branch*,
   branch = `main`, cartella = `/ (root)`.
3. Il file `CNAME` imposta già il dominio `www.giorgiopapitto-poesia.it`.

## Dominio GoDaddy (`giorgiopapitto-poesia.it`)

Nel pannello DNS di GoDaddy:

- **CNAME** — host `www` → valore `<tuo-utente>.github.io`
- **A** — host `@` → i quattro IP di GitHub Pages:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- *(opzionale, IPv6)* **AAAA** — host `@` →
  `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

In **Settings → Pages** di GitHub, inserisci `www.giorgiopapitto-poesia.it` come
*Custom domain* e attiva **Enforce HTTPS** (dopo la propagazione DNS).
Il dominio principale è `www`; la versione senza `www` viene reindirizzata automaticamente.

## Google Search Console (sito già indicizzato in passato)

Il vecchio sito Google Sites era già indicizzato. Per non perdere il posizionamento:

- `sitemap.xml` e `robots.txt` sono pronti. In Search Console aggiungi la proprietà
  del dominio e invia `https://www.giorgiopapitto-poesia.it/sitemap.xml`.
- I vecchi indirizzi continuano a funzionare:
  - `/home-page`, `/english` → reindirizzano alla home
  - `/directories` → reindirizza a `/pubblicazioni/`
  - `/pubblicazioni`, `/riconoscimenti`, `/contatti` → servite alle stesse URL
  - qualsiasi altro vecchio link finisce su `404.html`, che prova a reindirizzare
    automaticamente e, in caso contrario, mostra i collegamenti principali.
- **Verifica della proprietà:** il metodo più semplice con un dominio GoDaddy è il
  record **TXT** sul DNS fornito da Search Console. In alternativa, carica nella
  root il file HTML di verifica che ti dà Google (es. `googabc123.html`) e fai commit.

## Licenza

Tutti i testi e le poesie sono © Giorgio Papitto.
