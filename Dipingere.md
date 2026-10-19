# Dipingere

*[English](Painting)*

## Lo schermo

- **Barra in alto**: i menu *File*, *Modifica*, *Vista* e *App*, annulla/ripeti, l'**Auto** su cui lavori,
  **Carrozzeria** o **Vetri** (il banner del parabrezza, solo sulle auto che lo hanno: per lo più auto da corsa) e, a destra, **Esporta nel gioco…**.
- **Barra laterale**: gli strumenti, i livelli, le impostazioni del livello selezionato e il base coat.
- **Vista UV** (*Vista → Vista UV*, o il tasto **U**): mostra in un riquadro sull'auto la texture che stai
  costruendo, distesa, come la leggerà il gioco. All'avvio è spenta.

<table><tr>
<td valign="top"><img src="https://github.com/agastal/AceLiveryTool-Release/raw/main/media/panel-it.png" alt="La barra laterale con i pulsanti numerati" width="374"></td>
<td valign="top"><ol>
<li><b>Annulla · Ripeti</b>: Ctrl+Z · Ctrl+Y.</li>
<li><b>Vista (V)</b>: ruota l'auto, non dipinge.</li>
<li><b>Pennello (B)</b>: dipinge sul livello di pittura selezionato.</li>
<li><b>Gomma (E)</b>: cancella dal livello di pittura selezionato.</li>
<li><b>Sfumatura (G)</b>: riempie il livello di pittura da un colore a un altro.</li>
<li><b>Posiziona (M)</b>: clic sull'auto: mette lì l'immagine o il testo selezionato.</li>
<li><b>Parti (P)</b>: mostra il livello selezionato solo su alcune parti: cofano, portiere, paraurti…</li>
<li><b>Visibile</b>: la casella mostra o nasconde il livello.</li>
<li><b>+ Pittura</b>: un livello nuovo da dipingere.</li>
<li><b>+ Testo</b>: una scritta da posare sull'auto.</li>
<li><b>+ Immagine</b>: un logo o un'immagine (PNG, JPG, SVG).</li>
<li><b>+ Texture</b>: una texture intera già disegnata sul template UV.</li>
<li><b>Sposta su · giù</b>: l'ordine dei livelli: quello in alto copre gli altri.</li>
<li><b>Duplica</b>: copia il livello selezionato.</li>
<li><b>Elimina</b>: elimina il livello selezionato (Ctrl+Z lo riporta).</li>
</ol></td>
</tr></table>

## Muoversi

| | Strumento Vista | Pennello, Gomma, Sfumatura, Posiziona, Parti |
| --- | --- | --- |
| Ruotare | tasto sinistro | tasto destro |
| Zoom | rotella | rotella |
| Spostare la vista | tasto destro o centrale | tasto centrale |

## Strumenti

I pulsanti degli strumenti sono icone: due frecce che girano, un pennello, una gomma, un rettangolo a righe, quattro frecce, una selezione
con un puntatore. Passaci sopra per vederne il nome e il tasto.

- **Vista** (V): ruota l'auto; non dipinge niente.
- **Pennello** (B) e **Gomma** (E): dipingono sul livello di *pittura* selezionato, direttamente sull'auto. Il
  pennello è una sfera in 3D: un tratto passa su porte, parafanghi e paraurti senza cuciture, anche dove il layout UV
  li divide. Dipinge solo il lato del pannello rivolto verso di te.
- **Sfumatura** (G): trascina sull'auto da dove la sfumatura comincia a dove finisce; il livello di *pittura*
  selezionato si riempie dal colore **Da** al colore **A** (o, con **Fino a trasparente**, fino a niente). Oltre i due
  capi resta il colore del capo, su tutta l'auto: con una maschera (lo strumento *Parti*) resta dove vuoi. **Lineare**
  va dritta lungo il trascinamento, come lo vedi; **Radiale** fa cerchi intorno al punto di partenza. ⇅ scambia i due
  colori. Con **Simmetria sinistra/destra** l'altro lato dell'auto è uguale. Mentre trascini la vedi sull'auto, al
  rilascio resta; un clic senza trascinare non fa niente. Se stai dipingendo la maschera del livello, la sfumatura
  nasconde il livello al punto di partenza e lo lascia com'era alla fine: il livello sfuma via.
- **Posiziona** (M): clicca o trascina sull'auto per mettere lì l'immagine o il testo selezionato; **Maiusc** +
  trascina lo ingrandisce o rimpicciolisce, **Ctrl** + trascina lo ruota (premendo anche Maiusc, a passi di 15°).
- **Parti** (P): clicca una parte dell'auto (il cofano, una portiera, un paraurti…) e il livello selezionato si vede
  solo lì; Maiusc+clic nasconde di nuovo una parte. Il primo clic crea al livello una maschera; mentre lo strumento
  è attivo le parti nascoste sono rosse sull'auto. La barra di stato dice il nome della parte sotto il puntatore.
  - **Parte intera**: tutta la portiera, il cofano o il paraurti come li muove il gioco (su alcune auto da corsa il
    cofano è tutto il frontale, parafanghi compresi). Senza, o sulla scocca (tetto, fiancate, parafanghi), un clic
    prende un pezzo.
  - **Anche l'altro lato**: anche la parte corrispondente dall'altro lato dell'auto.

  Poi **Riempi col colore del pennello**, il pennello, le immagini e i testi di quel livello restano dentro le
  parti. Vedi [Livelli](Livelli#maschere).

Alcune parti restano nel colore scelto per l'auto nel garage del gioco (su qualche auto un alettone o alcune
finiture): una External Livery non le raggiunge, quindi l'editor le mostra in grigio e non le dipinge.

## Impostazioni del pennello

- **Pennello**: undici pennelli pronti, ognuno con la sua anteprima: Tondo duro, Tondo morbido, Spruzzo, Gesso, Fibra di carbonio,
  Setole, Pennarello, Pennino calligrafico, Schizzi, Puntinato, Stelle. Impostano punta e variazioni; colore, raggio
  e opacità restano i tuoi, e tutto si può ritoccare dopo.
- **Colore**, **Raggio** (in centimetri sull'auto; `[` e `]` lo cambiano), **Opacità**. Un cerchio sotto il
  puntatore mostra dove e quanto largo dipinge il pennello (due con la simmetria).
- **Punta**: **Tonda** (con **Durezza**), **Spruzzo** (puntini: **Densità** e **Grana** in millimetri), **Gesso**
  (una grana ferma sull'auto, come carta ruvida: **Densità** e **Grana**), **Carbonio** (una trama di fibra di
  carbonio nel colore del pennello: grigio scuro per il carbonio classico; **Grana** è la larghezza di un filo; poi
  **Riempi col colore del pennello** riempie di carbonio) o **Timbro** (stella, quadrato, riga,
  schizzo, setole, pennarello, pennino, oppure **Carica…** un'immagine qualsiasi: le parti trasparenti, o chiare se non
  ha trasparenza, non dipingono).
- **Variazioni**: **Spaziatura** tra le pennellate, **Rotazione**, **Segue la direzione del tratto**, **Rotazione
  casuale**, **Dimensione casuale**, **Dispersione**.
- **Linee dritte**: Maiusc + clic traccia una linea dritta dalla fine dell'ultimo tratto al punto cliccato; tenendo
  premuto si vede la linea mentre la si sposta, e resta dove si lascia il pulsante. Con Maiusc già premuto al primo
  tratto, la linea parte dal punto premuto. È dritta come la si vede: segue la carrozzeria sotto di essa.
- **Simmetria sinistra/destra**: ogni pennellata viene dipinta anche sull'altro lato dell'auto.
- **Pressione della penna**, con una tavoletta grafica (compare dopo il primo tocco della penna): **Il raggio segue la
  pressione della penna** e **Raggio minimo**, il raggio quando la penna sfiora appena. Su una tavoletta Wacom
  serve *Usa Windows Ink* attivo nelle sue proprietà: senza, la penna arriva come un mouse, senza pressione.

In un tratto il colore non si accumula oltre la sua opacità: ripassa con un tratto nuovo per scurire.

## Annullare

Ctrl+Z e Ctrl+Y (o *Modifica*, o le frecce nella barra in alto) annullano e ripetono ogni modifica: tratti,
riempimenti, maschere, livelli aggiunti, spostati o eliminati, impostazioni. Si possono annullare le ultime 12
operazioni di pittura (ognuna tiene una copia intera del livello in memoria video); le altre modifiche non hanno
questo limite.
