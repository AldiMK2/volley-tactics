# Volley Tactics 🏐

**Versione 0.19.2 beta** · IT / EN

Lavagna tattica interattiva e simulatore didattico di pallavolo indoor 5-1. Applicazione web statica, senza backend, account o dipendenze esterne di esecuzione.

## Funzioni

- Lavagna 2D con sei rotazioni, schemi modificabili, timeline libera e linee opzionali dei movimenti.
- Simulatore 3D classico su Canvas 2D, vista dall'alto, camera automatica e schermo intero.
- 58 scenari tecnici, inclusa la battuta dal basso; partita casuale al meglio dei cinque set e quiz interattivi.
- Effetti facoltativi per schiacciata, contatto a muro e battuta. La float include una deviazione laterale procedurale.
- Personalizzazione delle squadre, salvataggi locali e backup JSON; esportazioni grafiche.
- Modalità suspense: nessun punto di caduta anticipato o durata residua durante il punto casuale.

## Pubblicazione su GitHub Pages

1. Crea un repository pubblico denominato `volley-tactics` (nome suggerito).
2. Estrai lo ZIP della release e carica tutti i file nella radice del repository, incluso `.nojekyll`. Non caricare lo ZIP stesso.
3. Vai in **Settings → Pages → Build and deployment**.
4. Seleziona **Deploy from a branch**, branch `main`, cartella `/(root)` e salva.
5. Quando il deployment risulta completato, apri l'indirizzo indicato da Pages. Normalmente è `https://NOME-UTENTE.github.io/volley-tactics/`.

I percorsi sono relativi: non è necessario cambiare URL, usare npm o compilare il progetto. Per aggiornare il sito, sostituisci i file e fai commit. Aggiorna il nome della cache in `sw.js` per le release successive.

## Prova locale

Apri `index.html` per una prova immediata (senza service worker), oppure esegui nella cartella del progetto:

```sh
python -m http.server 8000
```

Apri `http://localhost:8000/`. La PWA richiede HTTPS o localhost. Il manifest e il service worker sono predisposti per il funzionamento offline dopo il primo caricamento online. L'installazione e il funzionamento offline effettivi vanno verificati sul sito pubblicato.

## Dati e limiti

Le preferenze e gli schemi sono conservati nel browser tramite localStorage, senza sincronizzazione cloud. Prima di cambiare indirizzo del sito o browser, esporta un backup JSON e poi importalo sul nuovo indirizzo. I dati salvati in locale non migrano automaticamente tra domini.

Il simulatore è didattico: movimenti e traiettorie sono procedurali e semplificati, non una simulazione biomeccanica o aerodinamica validata. Le posizioni e le regole vanno adattate al sistema di gioco e al campionato di riferimento.

## Release 0.19.0

Corretto il collegamento dei comandi per guide e contatti della V0.18.9. Verificati la timeline, i quiz, la camera, la partita, le traiettorie, i nuovi effetti e il cambio lingua in test locali. Nessuna licenza open source è stata assegnata automaticamente: scegliere una licenza prima di autorizzare il riuso del codice.

## Release 0.19.2

Aggiunta la dicitura di copyright bilingue nel footer e aggiornato il service worker.

## Copyright

© 2026 AldiMK2. Tutti i diritti riservati. / All rights reserved.

Nessuna licenza open source è concessa. La pubblicazione del repository non costituisce di per sé un’autorizzazione generale al riutilizzo del codice.


## Aggiornamento V0.19.3
- Nuova icona ufficiale dell'app, in sostituzione della precedente icona con la V su sfondo verde.
