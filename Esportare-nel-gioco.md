# Esportare nel gioco

*[English](Export-to-the-game)*

Assetto Corsa EVO accetta le tue livree come **External Livery**: una cartella in
`Saved Games\ACE\ExternalLiveries\`, collegata a **un'auto del tuo garage** (non al modello).

## Prima del primo export: salva l'auto nel garage

1. Nel gioco apri l'auto nel garage con un **allestimento base**. Le edizioni speciali con una livrea di fabbrica
   (per esempio le GR86 Trueno e Hakone Edition) non accettano livree esterne. Alcune auto non hanno nessun
   allestimento che le accetti.
2. Salva la configurazione. Solo allora l'auto esiste nei file del tuo garage, e l'app può collegarle una livrea.

## Esportare

**Esporta nel gioco…** (il pulsante arancione in alto a destra, *File → Esporta nel gioco…*, Ctrl+E) apre una piccola
finestra:

- **Nome livrea**: il nome della cartella della livrea. Il gioco non lo mostra: la livrea si riconosce dall'aspetto.
- **Auto del garage**: le tue auto salvate di questo modello, come *allestimento · salvata il data*. L'app sceglie la
  più recente il cui allestimento accetta le livree. Avvisa quando l'allestimento non le accetta, e quando l'auto è
  già collegata a un'altra livrea.
- **Esporta**: scrive la livrea in pochi secondi.

Il gioco mostra **una sola** livrea per auto del garage:

- Se l'auto è già collegata a una livrea, la finestra propone il nome di quella livrea: esportando la sostituisci.
- Con un altro nome, il primo clic lo segnala; un secondo clic su **Esporta** disattiva la vecchia livrea (vedi
  *Gestire le livree*: resta lì e si può riattivare) ed esporta quella nuova.
- Per tenere attive entrambe, dai a ognuna la sua auto del garage: nel gioco salva un'altra configurazione della
  stessa auto nel garage (una seconda auto in *My Cars*), poi sceglila in **Auto del garage**.
- Una cartella con lo stesso nome che esiste già viene sostituita solo dopo un secondo clic su **Esporta**.

La cartella contiene `external_livery.json` e texture PNG: `EXT_Skin_C.png` (i colori, sopra il base coat),
`EXT_Skin_R.png`, `EXT_Skin_M.png` e `EXT_Skin_CC.png` (rugosità, metallo e clear coat di ogni livello),
`EXT_Skin_CR.png` (rugosità del clear coat), `EXT_Skin_D.png` (tutta nera), e `EXT_Banner_C.png` per le auto con il
banner sul parabrezza, quando ne hai dipinto uno.

## Vederla nel gioco

1. **Riavvia il gioco**: legge le External Livery solo all'avvio. Fallo dopo ogni export.
2. Apri l'auto nel **Paint Shop** e scegli la livrea. La prima volta va scelta a mano.
3. L'immagine dell'auto nel garage si aggiorna quando ne salvi di nuovo la configurazione (per esempio cambia il numero di gara e conferma): il gioco la ridisegna solo allora.

Le parti nel colore del garage (su alcune auto un alettone o qualche finitura) restano di quel colore: una External
Livery non le raggiunge.

## Gestire le livree

*File → Gestisci le livree…* elenca tutte le livree in `Saved Games\ACE\ExternalLiveries` (tutte le auto, o una
scelta in **Auto**), con anteprima, l'auto a cui sono collegate (o *auto non più nel garage*), data e dimensione.
Segnala anche quando una livrea non è *mai applicata nel gioco*, e quando *un'altra livrea è collegata alla stessa
auto: il gioco ne mostra una sola*. Per ognuna:

- **Modifica** la apre nell'editor, anche una livrea non fatta con l'app: si apre la sua auto (se hai modifiche
  non salvate su un'altra auto, clicca **Modifica** una seconda volta per confermare) e la livrea diventa un
  livello in fondo, con il suo nome, i suoi colori e, se la livrea le ha, le sue mappe di rugosità, metallo e clear
  coat. Dipingi sopra, poi **Esporta**: nome e auto del garage sono già quelli della livrea, quindi viene riscritta
  al suo posto. Dove l'immagine colore della livrea è trasparente, l'export mette il colore di base. **Modifica**
  è disattivato per una livrea la cui auto non è più nel garage;
- **Disattiva** la toglie dal gioco senza eliminarla: l'app la sposta in `Saved Games\ACE\ExternalLiveries_off`,
  che il gioco non legge, e la mostra come *disattivata: il gioco non la vede*. **Riattiva** la rimette (il gioco la
  vede al prossimo avvio); non si può finché è attiva un'altra livrea sulla stessa auto, perché il gioco ne
  mostrerebbe una sola. È il modo per passare da una livrea all'altra della stessa auto;
- il pulsante **cartella** la apre in Esplora file;
- il **cestino** la sposta nel Cestino di Windows: cliccalo, poi **Eliminare?** per confermare. Si può recuperare
  dal Cestino.

**Apri la cartella delle livree** apre `Saved Games\ACE\ExternalLiveries` in Esplora file.
