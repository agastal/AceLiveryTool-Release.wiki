# Livelli

*[English](Layers)*

La livrea è una pila di livelli, quello in alto sopra gli altri. Clicca un livello per selezionarlo, spuntalo per
mostrarlo o nasconderlo; **▲ ▼** lo spostano, **Duplica** (due fogli) ed **Elimina** (il cestino) fanno quello
che dicono.

I pulsanti sotto l'elenco sono icone: un pennello, una T, un'immagine e una griglia con un piccolo **+** aggiungono
un livello di Pittura, Testo, Immagine o Texture. Passa il mouse su un pulsante per vederne il nome.

## Tipi di livello

- **+ Pittura**: un livello vuoto per pennello e gomma. **Riempi col colore del pennello** lo copre tutto (con una
  maschera, solo dove la maschera mostra).
- **+ Testo**: una scritta posata sull'auto. Scrivila nel riquadro (anche su più righe), scegli il **Font** (o
  **Carica…** un .ttf, .otf o .woff), **Grassetto**, **Corsivo**, **Colore**, **Contorno** e il suo spessore,
  **Spaziatura lettere**.
- **+ Immagine**: un PNG, JPG o SVG posato sull'auto: un logo, un numero, uno sponsor. Viene proiettato sulla
  carrozzeria come un adesivo, a cavallo di pannelli e curve.
- **+ Texture**: una texture intera già disegnata sul layout UV altrove (in un programma di grafica). **Taglio
  alfa** rende trasparenti i pixel meno opachi del taglio, per esempio le linee del layout rimaste in un PNG
  esportato.

Ogni auto parte bianca, con il **Template UV** (il layout UV della carrozzeria a linee bianche: una guida, nascosta
all'inizio, che si vede sull'auto ma non viene mai esportata) e un livello di **Pittura** vuoto. Le livree del
gioco non vengono proposte come punto di partenza.

## Posizionare immagini e testi

Con lo strumento **Posiziona**, trascina sull'auto: l'immagine segue la superficie. Nelle impostazioni del livello,
**Larghezza** (in centimetri) e **Rotazione**; **Anche sull'altro lato (simmetria)** la ripete specchiata sull'altro
lato in modo che le scritte restino leggibili; **Specchia l'immagine** la capovolge.

## Impostazioni del livello

- **Opacità** e **Fusione**: Normale, Moltiplica, Scherma, Sovrapponi.
- **Materiale**: **Rugosità**, **Metallo** e **Clear coat** propri del livello: una striscia opaca su un'auto
  lucida, un logo cromato. Arrivano nel gioco con la livrea.

## Maschere

**Aggiungi maschera** per nascondere parti di un livello senza cancellarle. Spunta **Dipingi la maschera**: ora il
pennello nasconde e la gomma mostra, e sull'auto le parti nascoste sono rosse. **Inverti** le scambia, **Rimuovi**
toglie la maschera. Un riempimento con una maschera è il modo più rapido per dipingere una zona pulita.

Lo strumento **Parti** (P) crea la maschera con un clic: il cofano, una portiera, un paraurti si vedono, il resto
è nascosto (vedi [Dipingere](Dipingere#strumenti)). Una maschera fatta così si ritocca con **Dipingi la maschera**
come ogni altra.

## Base coat

Sotto tutti i livelli c'è il **Base coat**: il suo **Colore** si vede dove la livrea è trasparente, con
**Rugosità**, **Metallo** e **Rugosità clear coat** propri. Una livrea può essere solo un base coat: nascondi tutti
i livelli e scegli il colore. L'export lo incorpora nella livrea, quindi nel gioco l'auto lo mostra qualunque
vernice abbia nel garage.

## Vetri

Sulle auto la cui carrozzeria ha un banner sul parabrezza (per lo più auto da corsa), **Vetri** in cima alla barra
laterale lo dipinge, con gli stessi strumenti e livelli. Le altre auto mostrano solo **Carrozzeria**.
