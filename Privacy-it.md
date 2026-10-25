# Privacy

*[English](Privacy)*

ACE Livery Tool non chiede account, e-mail o password, e non invia niente che riguardi te o il tuo PC.

## A cosa si collega

- **GitHub, questo repository**, e nient'altro: per sapere se c'è una versione nuova (all'avvio e una volta al
  giorno, a meno di spegnerlo dal menu *App*) e per scaricarla quando lo chiedi.

## Cosa legge e cosa scrive

- Legge i file del gioco dove li ha installati Steam, o nella cartella che scegli, per preparare le auto, e tiene
  il risultato in `%LOCALAPPDATA%\ace-livery-tool\cars` sul tuo PC.
- Legge le auto salvate nel tuo garage (`Saved Games\ACE\ProfileData`) per collegare una livrea a una di loro, e le
  livree in `Saved Games\ACE\ExternalLiveries` per elencarle.
- Tiene le sue impostazioni (lingua, ultima auto, la cartella del gioco che hai scelto, posizione e dimensione della
  finestra) in `%APPDATA%\com.aceliverytool.app` e `%LOCALAPPDATA%\com.aceliverytool.app`.
- Scrive solo lì, in `Saved Games\ACE\ExternalLiveries\` quando esporti o installi una livrea condivisa, e nei
  file di progetto e negli zip che salvi. Solo quando installi una livrea condivisa con **Usarla sulla mia auto** e
  un'auto nuova, aggiunge quell'auto al tuo garage (un file in `Saved Games\ACE\ProfileData\…\SavedCars`). Una
  livrea che elimini dall'app finisce nel Cestino; una che disattivi in
  `Saved Games\ACE\ExternalLiveries_off`.
- Niente del gioco è incluso nell'app né viene inviato da qualche parte.
