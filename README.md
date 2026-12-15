# Cecom S.N.C. – sito web

Sito vetrina di **Cecom S.N.C. di D'Agostino Lucio & C.** (Sant'Atto, Teramo): vendita trattori e macchine movimento terra, noleggio Cecom Rent, officina, ricambi e l'e-commerce AgerCom.

Sito statico in un solo file (`index.html`) con le immagini e i video nella cartella `img/`. Le pagine (Home, Azienda, Vendita, Cecom Rent, Officina, Ricambi, AgerCom, Contatti) sono sezioni dello stesso file, aperte con gli indirizzi `#azienda`, `#vendita` e così via.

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
