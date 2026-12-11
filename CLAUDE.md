# Gli Amici di Boyle · istruzioni di lavoro sul sito

Sito statico pubblicato con GitHub Pages su www.amicidiboyle.it. Il sito è curato da Silvio Zerbi, fondatore.
Scrivi in italiano, in prosa scorrevole. Nei testi nuovi non usare la lineetta lunga (—): va bene solo
quando fa parte di un titolo ufficiale. Per gli intervalli di date e orari usa il trattino medio (15:00–18:00, 21–22 Gen),
come nel resto del sito.

## Procedura fissa per ogni nuovo evento

Quando Silvio propone un evento, si fa sempre così, senza bisogno che lo ripeta.

### 1. Dati e materiali
- Usa solo i dati confermati da Silvio (locandina e programma ufficiali). Non inventare nulla:
  se manca un dato, chiedilo.
- La locandina ufficiale di solito arriva per email (Gmail): scaricala da lì.
  Controlla la data anche dentro la locandina e il programma, non solo nel nome del file allegato.
- File in `assets/eventi/`, con nome `citta-titolo-breve-anno`:
  - `…jpg`: locandina intera, ridotta a 900 px di larghezza;
  - `…-card.jpg`: ritaglio orizzontale 900×589 della locandina per la card della home,
    se a locandina intera il titolo finisce sotto la data e il badge;
  - `…pdf`: programma completo, se c'è.

### 2. Pagina Eventi (`eventi.html`), sezione «Prossimi appuntamenti»
- Nuova `<article class="evx-card">` dentro `#evxList`, **in ordine di data**. Copia la struttura di una card
  esistente: attributi `data-start`/`data-end` (ISO con fuso, es. `2027-01-30T15:00:00+01:00`), `data-city`,
  `data-title`, `data-when`, `data-place`, `data-pdf`, `data-poster`; locandina con lightbox, data, countdown,
  badge, `evx-org`, titolo, `evx-sub`, `evx-facts` (quando, dove, temi, relatori), pulsanti
  Iscriviti / Programma / + Calendario, `evx-note`.
- Lascia la classe esattamente `evx-card` come prima classe: lo script di archiviazione la cerca così.
- Se l'evento è proposto da un membro della Rete, aggiungi sopra i pulsanti il blocco `ev-proposer`
  («Proposto da … · membro della Rete di Boyle», con la foto da `assets/rete/thumb/` e il link a `rete.html`).
- Nel dizionario inglese `T.en` aggiungi le traduzioni delle chiavi nuove (`evxN_*`).
- Aggiungi l'`Event` ai dati strutturati JSON-LD in fondo alla pagina.
- Aggiorna le etichette statiche del radar nell'intestazione (`evLbl0`, `evLbl1`, `evLbl2`) con i prossimi eventi.

### 3. Home (`index.html`), sezione «Dove ci troverete»
- Nuova `<article class="glass-card appt-card appt-card--home reveal">` in `.appt-grid`, in ordine di data,
  copiando una card esistente: immagine, data, badge, `appt-meta`, titolo, `appt-sub`, `appt-facts`, pulsanti,
  `appt-note`. Il proponente della Rete, se c'è, va nella `appt-note`.
- Attributi `data-start`/`data-end` uguali a quelli della pagina Eventi.
- **`data-founder="Nome Cognome, …"`** se tra i relatori c'è un fondatore (quelli della sezione «I Fondatori»
  della home: Silvio Zerbi, Luigi Tarsia, Vincenzo Benenati, Dario Nicosia, Matteo Paganini): a evento concluso la card passa da sola in «Corsi, congressi e docenze».
- Aggiorna i puntini del carosello mobile (`.appt-dots`): uno per card.
- Traduzioni inglesi (`apptN_*`) nel dizionario `T.en`, `Event` nei dati strutturati JSON-LD,
  poi rigenera la home inglese con `node scripts/build_en.mjs`.

### 4. A evento concluso
Non serve fare niente a mano. Il workflow `.github/workflows/eventi-archivio.yml` (due volte al giorno) esegue
`scripts/eventi_archivio.py`, che:
- sposta la card in cima all'archivio «Eventi conclusi» della pagina Eventi;
- toglie l'evento da «Dove ci troverete» in home e, se ha `data-founder`, lo mette in testa a
  «Corsi, congressi e docenze» con immagine e programma.

Per verificarlo prima, prova lo script su una copia dei file con una data simulata:
`python3 scripts/eventi_archivio.py 2027-01-31T12:00:00+01:00`.

### 5. Controllo e pubblicazione
- Guarda le due pagine in un browser (desktop e mobile), senza errori JavaScript; i blocchi JSON-LD devono
  essere JSON valido.
- Apri una pull request con gli screenshot di home e pagina Eventi, desktop e mobile. Gli screenshot non
  devono restare nel sito: aggiungili in un commit e toglili in quello successivo.
- Poi fai il merge: Silvio controlla direttamente sul sito pubblicato e dice se gli piace o se va cambiato.
