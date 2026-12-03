# AI Wrapped — Local Analytics

Un'applicazione web single-file per generare il tuo **AI Wrapped** personale partendo dai dati esportati da **Google Gemini** (Google Takeout) e **ChatGPT** (`conversations.json`).

Tutta l'elaborazione avviene **100% in locale nel tuo browser**: nessun dato, conversazione o allegato viene mai caricato su server esterni.

---

## Funzionalità principali

* **Supporto multipiattaforma:** analizza singolarmente o unisce nello stesso riepilogo i dati di **Gemini** (`.json` o `.html`) e **ChatGPT** (`conversations.json`).
* **Filtro temporale:** esplora l'intero storico oppure filtra le statistiche per singolo anno.
* **Metriche e visualizzazioni:**
  * Totale prompt inviati, parole scritte, immagini/allegati caricati e giorni attivi.
  * Streak massima di giorni consecutivi e media giornaliera.
  * Heatmap annuale dell'attività quotidiana.
  * Grafici di distribuzione mensile e per fascia oraria (00–23).
  * Classifica delle parole più ricorrenti e record personali (giorno più intenso, ora di punta, prompt più lungo).
* **Privacy totale:** zero dipendenze esterne, zero backend, funzionamento completamente offline.

---

## Come usarlo in locale

1. **Scarica il file:**
   * Scarica `ai-wrapped.html` da questa repository (clicca sul file nell'elenco in alto e poi sull'icona **Download raw file**, oppure scarica l'intera repository da **Code → Download ZIP**).
2. **Apri l'applicazione:**
   * Fai doppio clic su `ai-wrapped.html` per aprirlo direttamente nel tuo browser (Chrome, Edge, Firefox, Safari). Non serve installare nulla né avviare server locali.
3. **Carica i tuoi dati:**
   * Trascina nell'area di caricamento i file esportati (puoi anche usare il pulsante **Prova con dati demo** per visualizzare subito un'anteprima).

---

## Come esportare i tuoi dati

### Da Google Gemini (Google Takeout)
1. Vai su [Google Takeout](https://takeout.google.com/) e clicca su **Deseleziona tutto**.
2. Scorri fino a **Le mie attività**, spunta la casella e clicca su **Tutti i dati dell'attività inclusi**.
3. Deseleziona tutto, seleziona esclusivamente **App Gemini** e conferma con **OK**.
4. Imposta (se disponibile) il formato **JSON**, poi clicca su **Passaggio successivo → Crea esportazione**.
5. Una volta scaricato ed estratto lo `.zip`, carica il file `Le mie attività.json` (o `.html`) dentro `ai-wrapped.html`.

### Da ChatGPT
1. Apri ChatGPT e vai su **Settings → Data controls → Export data**.
2. Conferma l'esportazione e scarica l'archivio `.zip` ricevuto via email.
3. Estrai lo `.zip` e carica il file `conversations.json` dentro `ai-wrapped.html`.
