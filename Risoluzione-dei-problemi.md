# Risoluzione dei problemi

*[English](Troubleshooting)*

**La preparazione delle auto dice che il gioco non è stato trovato.**
L'app cerca Assetto Corsa EVO nelle tue librerie di Steam. Se il gioco è altrove, clicca **Scegli la cartella
del gioco…** e scegli la cartella *Assetto Corsa EVO* (quella che contiene `content.kspkg`). Altrimenti controlla che
il gioco sia installato con Steam, poi riprova.

**La preparazione delle auto si ferma dopo un aggiornamento del gioco.**
Un aggiornamento può cambiare la struttura dei file del gioco; allora serve un aggiornamento anche dell'app.
Controlla gli aggiornamenti (*App → Controlla aggiornamenti*) e prepara di nuovo le auto.

**La finestra di export non elenca nessuna auto del garage.**
L'app collega una livrea a un'auto salvata nel garage del gioco. Nel gioco apri l'auto nel garage, salva la
configurazione, poi riapri la finestra di export.

**La livrea esportata non compare nel gioco.**
- Riavvia il gioco: legge le External Livery solo all'avvio.
- Scegli la livrea a mano nel **Paint Shop**: la prima volta il gioco non la sceglie da solo.
- Controlla l'allestimento: le edizioni speciali con una livrea di fabbrica non accettano livree esterne (la
  finestra di export lo segnala). Salva l'auto con un allestimento base ed esporta su quella.
- Controlla che nessun'altra livrea sia collegata alla stessa auto: il gioco ne mostra una sola. *File → Gestisci le
  livree…* le segnala.

**Le modifiche non si vedono nel gioco.**
Riavvia il gioco dopo ogni export. L'immagine dell'auto nel garage si aggiorna quando ne salvi di nuovo la
configurazione (per esempio cambia il numero di gara e conferma): il gioco la ridisegna solo allora.

**Un alettone o una finitura restano del loro colore.**
Quelle parti prendono il colore scelto per l'auto nel garage: una External Livery non le raggiunge. L'editor le
mostra in grigio.

**L'editor è lento.**
Dipinge su texture 4096×4096. Chiudi gli altri programmi che usano la scheda video; i pennelli molto grandi a
spruzzo o a timbro sono i più pesanti.

**Windows SmartScreen non fa partire il setup.**
Scegli *Ulteriori informazioni → Esegui comunque*: il setup non ha una firma digitale. `antivirus.txt` nella
release è una scansione Microsoft Defender di quel file, e `SHA256SUMS.txt` ti permette di verificare di avere lo
stesso file.

Altro? Apri una issue in questo repository con cosa hai fatto e cosa hai visto.
