# Cecom S.N.C. – sito web

Sito vetrina di **Cecom S.N.C. di D'Agostino Lucio & C.** (Sant'Atto, Teramo): vendita trattori e macchine movimento terra, noleggio Cecom Rent, officina, ricambi e l'e-commerce AgerCom.

Sito statico: ogni pagina ha il suo indirizzo e il suo file (`/index.html`, `/azienda/`, `/vendita/`, `/noleggio/`, `/officina/`, `/ricambi/`, `/agercom/`, `/contatti/`), con titolo, descrizione, canonical, Open Graph e dati strutturati Schema.org propri. Immagini e video sono nella cartella `img/`.

I file delle pagine sono generati dallo script di build di Easy Ware a partire da un unico sorgente: per modificare il sito conviene chiedere la modifica sul sorgente e rigenerare, non correggere a mano le singole pagine.

## SEO
- `sitemap.xml` e `robots.txt` nella cartella principale
- dati strutturati: AutoDealer/LocalBusiness con reparti (Cecom Rent, Officina, Ricambi), WebSite, WebPage, BreadcrumbList, FAQPage (home), Service (noleggio, officina)
- `vercel.json`: URL puliti con barra finale, cache delle immagini
- immagini con nomi descrittivi (es. `trattori-deutz-fahr-sede-cecom-teramo.webp`) e testi alternativi

## Vedere il sito in locale

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

## Pubblicazione con GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → branch `main`, cartella `/ (root)`.

## Note
- I moduli di contatto sono solo grafici: vanno collegati a un servizio di invio (es. Formspree, un endpoint PHP o il CMS di destinazione).
- La galleria Instagram usa 12 post salvati nel sito; per l'aggiornamento automatico serve un feed (es. Behold) o le API Instagram.
- I pulsanti Facebook e TikTok puntano a una ricerca finché non vengono inseriti i link delle pagine ufficiali.
- Le foto grandi hanno una versione leggera `-m.webp` usata su telefono e tablet.

Realizzato da [Easy Ware](https://www.easy-ware.it).
