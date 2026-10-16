# Installazione

*[English](Installation)*

## Requisiti

- Windows 10 o 11, 64 bit.
- Assetto Corsa EVO installato con **Steam** (l'app lo trova nelle tue librerie di Steam, o ne scegli tu la
  cartella).
- Una scheda video che fa girare il gioco basta e avanza. L'editor lavora su texture 4096×4096, la misura delle
  livree del gioco; servono circa 1-2 GB di memoria video.
- Circa 600 MB su disco, quasi tutti per le auto preparate (circa 550 MB).

## Installare

1. Scarica `AceLiveryTool-<versione>-setup.exe` da [Releases](https://github.com/agastal/AceLiveryTool-Release/releases/latest).
2. Avvialo. Installa solo per il tuo utente di Windows: non chiede diritti di amministratore.
3. Il setup non ha una firma digitale di codice, quindi Windows SmartScreen può dire "PC protetto da Windows".
   Scegli **Ulteriori informazioni → Esegui comunque**. Ogni release riporta lo SHA-256 del setup (`SHA256SUMS.txt`)
   e una scansione di Microsoft Defender di quel file (`antivirus.txt`).

## Primo avvio: preparare le auto

L'app non contiene niente del gioco. Al primo avvio mostra **Preparare le auto**: clicca **Prepara le auto dal
gioco**. Legge le 71 auto dal `content.kspkg` della tua installazione (le carrozzerie con le ruote, e il layout UV
di ogni carrozzeria) e le tiene in `%LOCALAPPDATA%\ace-livery-tool\cars`. Ci vuole circa un minuto; la finestra
mostra cosa sta facendo, poi l'editor si apre su un'auto.

Il pannello mostra la cartella del gioco da cui legge (*Gioco: …*). Se il gioco non è nelle tue librerie di Steam,
o ne hai più di una copia, clicca **Scegli la cartella del gioco…** e scegli la cartella *Assetto Corsa EVO* (quella
che contiene `content.kspkg`). L'app se la ricorda.

Rifallo dopo un aggiornamento del gioco che cambia le auto: nell'elenco **Auto** della barra in alto scegli
**Prepara di nuovo le auto dal gioco…**.

Quando una nuova versione dell'app ha bisogno di più informazioni dalle auto (la 0.2.0 legge le loro parti, per lo
strumento **Parti**), le prepara di nuovo da sola al primo avvio, con una nota nel pannello. Se allora il gioco non
si trova, l'editor si apre con le auto che ha; **Più tardi** la salta fino alla prossima versione di questo tipo.

## Disinstallare

Impostazioni di Windows → App → ACE Livery Tool → Disinstalla. Le auto preparate restano in
`%LOCALAPPDATA%\ace-livery-tool`: cancella anche quella cartella per liberare lo spazio. Le tue livree in
`Saved Games\ACE\ExternalLiveries` e i tuoi file di progetto non vengono mai toccati.
