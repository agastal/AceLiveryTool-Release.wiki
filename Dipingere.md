# Dipingere

*[English](Painting)*

## Lo schermo

- **Barra in alto**: i menu *File*, *Modifica* e *App*, annulla/ripeti, l'**Auto** su cui lavori.
- **Barra laterale**: **Carrozzeria** o **Vetri** (il banner del parabrezza, solo sulle auto che lo hanno: per lo
  più auto da corsa), gli strumenti, i livelli, le impostazioni del livello selezionato, il base coat e, per
  ultimo, **Esporta nel gioco…**.
- **Vista UV** (in alto a destra sull'auto): mostra la texture che stai costruendo, distesa, come la leggerà il gioco.

## Muoversi

| | Strumento Vista | Pennello, Gomma, Posiziona |
| --- | --- | --- |
| Ruotare | tasto sinistro | tasto destro |
| Zoom | rotella | rotella |
| Spostare la vista | tasto destro o centrale | tasto centrale |

## Strumenti

- **Vista** (V): ruota l'auto; non dipinge niente.
- **Pennello** (B) e **Gomma** (E): dipingono sul livello di *pittura* selezionato, direttamente sull'auto. Il
  pennello è una sfera in 3D: un tratto passa su porte, parafanghi e paraurti senza cuciture, anche dove il layout UV
  li divide. Dipinge solo il lato del pannello rivolto verso di te.
- **Posiziona** (M): clicca o trascina sull'auto per mettere lì l'immagine o il testo selezionato.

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
