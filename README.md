# Giovanni Drago

Sito personale di ricerca in inglese. Hugo genera HTML statico da Markdown e front matter. Il browser carica un foglio di stile e una favicon locale, con IBM Plex Mono servito in locale. Il tema segue la preferenza del dispositivo.

| Percorso | Contenuto |
| --- | --- |
| `content/` | Pagine, articoli, pubblicazioni e progetti |
| `archetypes/` | Modelli di front matter per i nuovi contenuti |
| `layouts/` | Template HTML e regole di rendering Markdown |
| `assets/css/main.css` | Tipografia, spaziature, temi e stili del codice |
| `static/` | Favicon e font IBM Plex Mono con licenza SIL OFL |
| `hugo.yaml` | Navigazione, URL, tag e configurazione del generatore |
| `.github/workflows/pages.yaml` | Build e deploy su GitHub Pages |

## Installazione e avvio locale

Installa Hugo Extended 0.154.5, la versione fissata nella CI, seguendo la guida per il tuo sistema operativo. Git serve per inviare i contenuti al repository. [Installazione di Hugo](https://gohugo.io/installation/).

Dalla radice del progetto verifica l'installazione e avvia il server.

```sh
hugo version
hugo server
```

Apri `http://localhost:1313/`. Per includere le bozze nell'anteprima locale, usa `hugo server --buildDrafts`.

## Primo articolo

```sh
hugo new content blog/mio-articolo.md
```

Compila titolo, data, descrizione e tag, poi scrivi il testo. Puoi usare gli stessi tag in più articoli, per esempio `web-security` o `technical-notes`. I filtri per argomento compaiono da sei articoli pubblicati in su, quando almeno due tag hanno almeno due articoli ciascuno. `lastmod` indica una revisione, `author` permette di indicare l'autore e `toc: true` abilita l'indice. L'URL usa il nome del file o lo `slug` esplicito, quindi puoi correggere il titolo dopo la pubblicazione lasciando stabile l'URL.

Scrivi il codice in blocchi Markdown con il nome del linguaggio e usa le note a piè di pagina o una sezione References per la bibliografia. Per le immagini locali puoi usare un bundle `content/blog/mio-articolo/index.md` con i file immagine nella stessa directory. In un'immagine autonoma, `![Testo alternativo](grafico.png "Didascalia")` aggiunge una didascalia. Per le formule usa `\( ... \)` in linea o `$$ ... $$` su righe separate. Hugo genera MathML durante la build.

Per pubblicare, imposta `draft: false`, usa una data corrente o passata e fai commit e push sul branch predefinito. Il deploy aggiorna homepage, archivio, pagine dei tag, RSS e sitemap.

Blog, Projects e Publications condividono la stessa tassonomia. Assegna i tag nel front matter Markdown, per esempio `tags: ["Digital Forensics", "Network Forensics"]`. Riusa lo stesso nome per lo stesso argomento. Hugo genera una pagina per tag che raccoglie i contenuti pubblicati di tutte e tre le sezioni.

## Pubblicazioni, progetti e bozze

```sh
hugo new content publications/nome-pubblicazione.md
hugo new content projects/nome-progetto.md
```

Per una pubblicazione compila i campi disponibili nell'archetipo. Usa in `doi` l'identificatore senza prefisso, in `pdf` e `repository` i rispettivi URL e in `bibtex` la citazione come stringa YAML, anche su più righe. `materials` accetta una lista di voci con `name` e `url`. Lascia vuoti i dati ancora in sospeso. Per un progetto indica descrizione, `technologies`, repository ed eventuali nomi dei file o delle directory dei post correlati, senza estensione, in `related_posts`.

`draft: true` esclude il contenuto dalla build di produzione. Chi può accedere al repository può vedere i file sorgente e la loro cronologia. La scheda locale del manoscritto è esclusa da Git tramite `.gitignore` finché la diffusione non è autorizzata. Tieni il PDF e gli eventuali materiali riservati fuori dal repository.

## Colori e tipografia

Modifica i colori in `:root` e nel blocco `prefers-color-scheme: dark` di `assets/css/main.css`. Le variabili `--sans` e `--mono` controllano rispettivamente testo e codice. La larghezza massima del layout è impostata in `.site-shell`.

## Build e deploy

```sh
hugo --minify --cleanDestinationDir
```

Hugo scrive l'HTML e gli asset in `public/`. La configurazione usa `https://gv32.github.io/` per gli URL di produzione. `hugo server` continua a servire l'anteprima all'indirizzo locale.

In GitHub apri **Settings → Pages** e seleziona **GitHub Actions** come sorgente. Ogni push su `main` avvia il workflow, che legge il base URL da Pages, esegue la build e pubblica `public/`. Abilita **Enforce HTTPS** quando disponibile. Le intestazioni HTTP sono gestite da GitHub Pages. [Deploy con workflow personalizzati](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

Per un dominio personalizzato, verifica prima la proprietà del dominio su GitHub, aggiungilo in **Settings → Pages → Custom domain** e configura i record DNS indicati da GitHub per il dominio principale o il sottodominio. Quando il certificato è pronto, abilita **Enforce HTTPS** e rilancia il workflow sul branch predefinito per aggiornare gli URL generati. [Configurazione del dominio](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
