# Netto

Web app personale per tenere il proprio **stato patrimoniale** anno per anno: attivo, passivo e patrimonio netto in una tabella a T, una guida passo passo per compilare ogni anno, una sezione mutuo con piano di ammortamento e simulatore di estinzioni parziali, e una panoramica con grafici e indicatori.

## Come usarla

1. Scarica il file `index.html` (oppure tutto lo zip della repository) e aprilo con il browser (Chrome, Safari, Firefox, Edge). Non serve installare nulla né una connessione a internet, a parte il font.
2. Premi **Inizia a compilare il 2024** e segui la sezione **Compila l'anno**.

## Dove finiscono i dati

I dati restano **solo nel browser del dispositivo** su cui usi l'app (localStorage), non vengono inviati da nessuna parte.

- Se cambi browser o dispositivo, oppure cancelli i dati di navigazione, non li ritrovi: usa **Scarica backup (JSON)** in fondo alla pagina ogni tanto.
- Per spostare i dati su un altro dispositivo, o dalla versione su claude.ai a questa, usa **Scarica backup** da una parte e **Importa backup** dall'altra.

## Sezioni

- **Panoramica**: patrimonio netto, indicatori (indebitamento, fondo emergenza, tasso di risparmio, patrimonio immobilizzato, copertura dei debiti, quota investita, crescita) e grafici negli anni.
- **Compila l'anno**: guida in 11 passaggi con voci suggerite, dove trovare ogni valore e calcolatori per casa (quotazione OMI) e auto.
- **Bilancio a T**: tutte le voci dell'anno, modificabili.
- **Mutuo**: rata, debito residuo aggiornato ogni mese, piano di ammortamento, estinzioni parziali, cambi di tasso e simulatore. Il residuo al 31/12 compare da solo tra i debiti di ogni anno.
- **Come valutare**: le regole per dare un valore a ogni voce.
