# Dipingere

*[English](Painting)*

## Lo schermo

- **Barra in alto**: i menu *File*, *Modifica* e *App*, annulla/ripeti, l'**Auto** su cui lavori.
- **Barra laterale**: **Carrozzeria** o **Vetri** (il banner del parabrezza, solo sulle auto che lo hanno: per lo
  più auto da corsa), gli strumenti, i livelli, le impostazioni del livello selezionato, il base coat e, per
  ultimo, **Esporta nel gioco…**.
- **Vista UV** (in alto a destra sull'auto): mostra la texture che stai costruendo, distesa, come la leggerà il gioco.

## Muoversi

| | Strumento Vista | Pennello, Gomma, Posiziona, Parti |
| --- | --- | --- |
| Ruotare | tasto sinistro | tasto destro |
| Zoom | rotella | rotella |
| Spostare la vista | tasto destro o centrale | tasto centrale |

## Strumenti

I pulsanti degli strumenti sono icone: due frecce che girano, un pennello, una gomma, quattro frecce, una selezione
con un puntatore. Passaci sopra per vederne il nome e il tasto.

- **Vista** (V): ruota l'auto; non dipinge niente.
- **Pennello** (B) e **Gomma** (E): dipingono sul livello di *pittura* selezionato, direttamente sull'auto. Il
  pennello è una sfera in 3D: un tratto passa su porte, parafanghi e paraurti senza cuciture, anche dove il layout UV
  li divide. Dipinge solo il lato del pannello rivolto verso di te.
- **Posiziona** (M): clicca o trascina sull'auto per mettere lì l'immagine o il testo selezionato.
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

- **Colore**, **Raggio** (in centimetri sull'auto; `[` e `]` lo cambiano), **Opacità**.
- **Punta**: **Tonda** (con **Durezza**), **Spruzzo** (puntini: **Densità** e **Grana** in millimetri) o **Timbro**
  (stella, quadrato, riga, schizzo, oppure **Carica…** un'immagine qualsiasi: le parti trasparenti, o chiare se non
  ha trasparenza, non dipingono).
- **Variazioni**: **Spaziatura** tra le pennellate, **Rotazione**, **Segue la direzione del tratto**, **Rotazione
  casuale**, **Dimensione casuale**, **Dispersione**.
- **Simmetria sinistra/destra**: ogni pennellata viene dipinta anche sull'altro lato dell'auto.

In un tratto il colore non si accumula oltre la sua opacità: ripassa con un tratto nuovo per scurire.

## Annullare

Ctrl+Z e Ctrl+Y (o *Modifica*, o le frecce nella barra in alto) annullano e ripetono ogni modifica: tratti,
riempimenti, maschere, livelli aggiunti, spostati o eliminati, impostazioni. Si possono annullare le ultime 12
operazioni di pittura (ognuna tiene una copia intera del livello in memoria video); le altre modifiche non hanno
questo limite.
