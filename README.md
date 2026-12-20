# GDPR Explorer

Sito statico per consultare il Regolamento (UE) 2016/679 in italiano.

## Contenuto della cartella

- `index.html`: il sito
- `gdpr.json`: il testo del regolamento (articoli, considerando, collegamenti, giurisprudenza)
- `privacy.html`: l'informativa privacy, da completare
- `fonts/`: i caratteri Inter e Spectral ospitati in locale, con le relative licenze (SIL Open Font License)

## Prima di pubblicare

Apri `privacy.html` e completa le parti evidenziate in giallo:

1. data di aggiornamento;
2. nome e indirizzo email del titolare;
3. nome del servizio di hosting e link alla sua informativa privacy;
4. eventuale trasferimento fuori dall'UE e strumento che lo autorizza;
5. periodo di conservazione dei log.

Le informazioni ai punti 3-5 si trovano nell'informativa del servizio di hosting che scegli.

## Provarlo sul computer

Il sito legge `gdpr.json` con una richiesta al server, quindi non funziona aprendo `index.html` con un doppio clic. Per provarlo in locale, apri un terminale nella cartella ed esegui:

```
python3 -m http.server 8000
```

poi visita `http://localhost:8000` nel browser.

## Pubblicarlo con GitHub Pages

1. Crea un account su github.com, se non lo hai.
2. Crea un nuovo repository pubblico, ad esempio `gdpr-explorer`.
3. Nel repository scegli **Add file › Upload files** e trascina tutto il contenuto di questa cartella (compresa la cartella `fonts`).
4. Vai in **Settings › Pages**, alla voce *Source* scegli **Deploy from a branch**, poi il branch `main` e la cartella `/ (root)`, e salva.
5. Dopo uno o due minuti il sito è online all'indirizzo `https://tuonome.github.io/gdpr-explorer/`.

Per usare un dominio tuo, acquistalo da un registrar e inseriscilo in **Settings › Pages › Custom domain**, seguendo le istruzioni di GitHub per i record DNS.

## Alternativa: Netlify o Cloudflare Pages

Crea un account e trascina l'intera cartella nella pagina di caricamento ("deploy manually" o "upload assets"). Il sito viene pubblicato subito su un indirizzo provvisorio, che puoi sostituire con un dominio tuo.

## Fonti e licenze

- Testo del regolamento: versione italiana consolidata al 23 maggio 2018, dai file Formex dell'Ufficio delle pubblicazioni dell'UE. Il riutilizzo è consentito citando la fonte (decisione 2011/833/UE). Fa fede solo il testo pubblicato nella Gazzetta ufficiale.
- Considerando correlati: secondo i riferimenti della versione annotata del Garante, con valore indicativo.
- Caratteri: Inter e Spectral, SIL Open Font License 1.1.
