# AI Wrapped

Il tuo anno con l’AI, in stile Spotify Wrapped. Carichi l’export delle tue chat con **Gemini**, **ChatGPT** e **Claude** e ottieni una storia a card con i tuoi numeri, da salvare come immagini JPEG per Instagram, WhatsApp o dove vuoi.

È una singola pagina HTML, senza backend e senza installazione. **I tuoi dati non lasciano mai il browser.**

<!-- Aggiungi uno screenshot: ![Anteprima](docs/anteprima.png) -->

## Cosa mostra

Le card si scorrono con un tap (destra avanti, sinistra indietro, tieni premuto per fermare) oppure con le frecce della tastiera.

| Card | Contenuto |
| --- | --- |
| Intro | Periodo analizzato e app incluse |
| Prompt | Quanti prompt, in quanti giorni diversi, media al giorno |
| Ora di punta | L’ora in cui scrivi di più e un’etichetta ("Sei un nottambulo") |
| Parole | Le 5 parole che usi più spesso |
| Categorie | I 5 argomenti più frequenti (programmazione, elettronica, studio…) |
| Giorno più intenso | Il giorno con più prompt e la serie di giorni consecutivi più lunga |
| Mese | Il mese in cui hai chiesto di più |
| Prompt più lungo | Parole del prompt più lungo, parole totali, file allegati |
| Il tuo AI preferito | Quota di prompt per app (solo se carichi più app) |
| Uno contro l’altro | Parole a prompt, ora di punta e tema preferito per ciascuna app (solo multiapp) |
| Acqua | Stima dell’acqua legata ai tuoi prompt, con paragoni (bicchieri, secchi, vasche, piscine) |
| Riepilogo | Tutti i numeri principali in una card |

Puoi filtrare per **anno** e per **app** prima di iniziare.

## Come ottenere i dati

Scarica l’export di ogni servizio che vuoi includere. I nomi dei menù possono cambiare nel tempo.

**Gemini**
1. Vai su [Google Takeout](https://takeout.google.com).
2. Seleziona solo *La mia attività* e, tra i dettagli, solo l’attività delle app Gemini.
3. Scegli il formato JSON (o HTML) e scarica.

**ChatGPT**
1. Impostazioni › Controllo dei dati › Esporta dati.
2. Ricevi un’email con uno zip.
3. Estrai `conversations.json`.

**Claude**
1. Impostazioni › Privacy › *Export data*, da web o da Claude Desktop (non dalle app iOS/Android).
2. Ricevi un’email con il link allo zip. Il link scade dopo 24 ore e può funzionare una sola volta, quindi scaricalo subito.
3. Estrai `conversations.json`. Non include il contenuto dei file che avevi caricato.

## Come si usa

1. Apri la pagina (vedi sotto per pubblicarla).
2. Trascina uno o più file nell’area di caricamento. Puoi caricare più app insieme.
3. Scegli l’app e il periodo, poi premi **Inizia**.
4. Per salvare, usa **Salva card (JPEG)** o **Salva tutte (zip)**.

Le immagini sono JPEG **1080×1920** (formato verticale delle storie). Testi e forme sono nella parte centrale, per non finire sotto le barre di Instagram.

## Formati supportati

| App | File | Riconoscimento |
| --- | --- | --- |
| Gemini | Takeout JSON o HTML dell’attività | Elenco con `time` e `title`, oppure HTML Takeout |
| ChatGPT | `conversations.json` | Elementi con `mapping` |
| Claude | `conversations.json` | Elementi con `chat_messages` |

Vengono contati solo i **tuoi** messaggi (i prompt), non le risposte. Il parser di Claude è scritto sulla struttura attuale dell’export: se cambia, la funzione `pClaude` in `index.html` è il punto da aggiornare.

## Privacy

- Il file viene letto e analizzato **solo nel browser**. Non c’è nessun server e nessun invio di dati.
- La pagina scarica da internet solo librerie e font: [html2canvas](https://html2canvas.hertzen.com) e [JSZip](https://stuk.github.io/jszip/) da cdnjs, il font Bricolage Grotesque da Google Fonts. Se vuoi evitare anche queste richieste, scarica i file e servili dalla repository.
- Le immagini che salvi contengono numeri e parole ricorrenti della tua attività: controlla prima di condividerle.

## Come sono calcolate alcune cose

**Categorie.** Ogni prompt viene assegnato alla categoria con più parole chiave trovate nel testo. È un metodo semplice e approssimativo: i prompt brevi o generici finiscono tra i non classificati. Le categorie sono nella costante `CATS` e puoi modificarle o aggiungerne.

**Acqua.** È una stima a ordine di grandezza, non una misura. Ogni prompt vale una quantità fissa:

| Stima | Valore per prompt | Fonte |
| --- | --- | --- |
| Gemini | 0,26 ml | Dato di Google (agosto 2025): prompt mediano, solo acqua di raffreddamento nei data center, non verificato da terzi |
| ChatGPT | circa 0,3 ml | Dichiarazione di Sam Altman (circa un quindicesimo di cucchiaino) |
| Claude | 0,3 ml | Nessun dato pubblico: valore assunto, dello stesso ordine di grandezza |
| Stima prudente | 50 ml | Ricerche accademiche che includono anche l’acqua usata dalle centrali elettriche |

I valori `LO` (per app) e `HI` sono in `index.html`. Un prompt con ragionamento lungo o con immagini consuma di più di uno mediano.

## Pubblicare su GitHub Pages

1. Crea una repository e carica `index.html` e `README.md` nella radice.
2. Vai su *Settings › Pages*.
3. In *Build and deployment* scegli *Deploy from a branch*, branch `main`, cartella `/ (root)`.
4. Dopo qualche minuto la pagina è online su `https://<tuo-username>.github.io/<nome-repo>/`.

Puoi anche aprire `index.html` direttamente nel browser: funziona in locale. Il salvataggio delle immagini usa un normale download del browser.

## Struttura

```
.
├── index.html   # tutta l’app: HTML, CSS e JavaScript
└── README.md
```

## Personalizzare

Tutto è in `index.html`:

- `CATS`: categorie e parole chiave.
- `LO` e `HI`: stime dell’acqua per prompt.
- `STOP`: parole da ignorare nella card delle parole più usate.
- Le classi `.s1`…`.s12` nel CSS: colori di ogni card. Le dimensioni usano la variabile `--u` (1% della larghezza della card), così l’anteprima e le immagini salvate restano identiche.

## Limiti noti

- Le card non sono pensate per export molto grandi (decine di migliaia di prompt): la lettura del file avviene tutta in memoria.
- Gemini salva nell’attività soprattutto i prompt: le risposte spesso non ci sono.
- Su alcuni browser mobili (soprattutto iOS) il salvataggio può aprire l’immagine invece di scaricarla: tienila premuta per salvarla.
- Non è un prodotto ufficiale di Google, OpenAI o Anthropic.

## Licenza

Scegline una (ad esempio MIT) e aggiungi un file `LICENSE`.
