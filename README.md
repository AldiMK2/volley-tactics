# Volley Tactics 🏐

**Versione 0.35.0 beta (candidata al collaudo)** · IT / EN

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


## Aggiornamento V0.24.0
- Nuova icona ufficiale dell'app, in sostituzione della precedente icona con la V su sfondo verde.


## V0.24.0
Nuova palette navy/oro, interfaccia mobile compatta e lavagna libera con mappa modificabile. Le posizioni manuali vengono salvate in locale per schema, rotazione e fase, separatamente dalla simulazione automatica. Sono incluse anche nel backup JSON.

## V0.24.0 – Rotazioni delle due squadre
Selezione P1–P6, ruoli avversari stabili (P, S1, C1, O, S2, C2), cambio palla e formazione animata prima del servizio. Le sei identità avversarie precedentemente A1–A6 vengono reinterpretate in quest’ordine; non è previsto un libero avversario separato. Gli scambi restano scenari didattici guidati.

## V0.22.0 — Workspace redesign
Menu iniziale a sei accessi, selezione modalità nel simulatore, pannello opzioni sovrapposto, impostazione rotazioni iniziali della partita. Motore di gioco invariato.


## V0.23.0 — Roster & Libero
Rose per entrambe le squadre, scelta L/L2 e colore distinto, cambi ordinari manuali tra punti (8 per set, stesso ruolo, un cambio per interruzione per squadra), ingressi/uscite animati nel simulatore. I rimpiazzi dei centrali in seconda linea sono automatici; il centrale serve in zona 1. I cambi ordinari non sono ancora automatici, non sono gestiti doppi cambi simultanei o eccezionali. La lavagna tattica principale conserva il comportamento precedente.

### Prova dei cambi
Home → Squadre e rosa → Personalizza entrambe le squadre. Aggiungere riserve del ruolo desiderato, impostare L/L2 e salvare. Nella partita disattivare Scambi automatici, concludere il punto, aprire Cambi, confermare una sostituzione e avviare Prossimo punto. La rosa è bloccata durante la partita e il replay del punto precedente conserva la formazione originale.

### Verifiche
Test Chromium su 390×844, 844×390 e 1366×768; 216 configurazioni di libero e 1.962 scenari / 16.398 contatti tecnici; limite di otto cambi, rientro e reset per set. Fonti: https://marche.federvolley.it/2026/10/01/fipav-marche-societa-a-confronto-sulle-novita-della-stagione-2026-2027/ e https://www.fivb.com/volleyball/the-game/official-volleyball-rules/ . Non costituisce una certificazione di conformità arbitrale.


## V0.24.0 · Rotation & Rules
Attesa del servizio, evento esplicito di svincolo FIPAV 2026/27 e movimento dei ricevitori prima del colpo. Opzioni > Vincoli: controllo didattico delle impronte dei piedi e relazioni di posizione. Il controllo segnala le anomalie, non assegna automaticamente falli. Fonte: https://www.federvolley.it/documenti-UG (precisazioni 09.10.2026), https://piemonte.federvolley.it/regole-di-gioco-cosa-cambia/ .

## V0.25.0 – Tactical Engine
- Scambi tattici di entrambe le squadre dal primo gesto del servizio. Sostituzioni e rotazioni restano a gioco fermo.
- P della formazione rappresentata su ciascun lato del tabellone; servizio successivo indicato separatamente.
- Strategie indipendenti: ricezione a 2–5, difesa perimetrale/centro avanzato, copertura a 2 o 3 compagni vicini (oltre al palleggiatore). Preferenze locali, non incluse nel backup JSON.
- Modello 5-1 guidato: non è un motore autonomo, non garantisce assenza di collisioni, le scelte di ricezione sono predefinite, la lavagna tattica principale non viene riscritta.


## V0.26.0 – Human Movement
- Coordinazione locale delle traiettorie dei sei compagni per squadra: distanza obiettivo 0,72 m, previsione degli avvicinamenti e deviazioni limitate. I riferimenti di contatto, le formazioni vincolate e i tempi della palla sono conservati.
- Ritardo parziale di reazione allo svincolo (finestra di 0,14 s), applicato quando il percorso lo consente.
- Animazioni differenziate per camminata, corsa, spostamenti laterali, passi incrociati e arretramento. Le rincorse e i gesti tecnici mantengono priorità.
- Verifiche Chromium: 108 configurazioni (36 combinazioni di rotazione × 3 scenari: kill, serve_float, def_block), 8.436 campioni coppia sotto 0,72 m prima e 3.867 dopo (-54,2%); 864 riferimenti di contatto invariati; velocità massima 4,5 m/s nel tempo interno; nessuno spostamento anticipato o irregolarità iniziale rilevata dal modello. UI verificata a 390×844, 844×390 e 1366×768.
- Limiti: coordinazione geometrica dei centri, non collisioni anatomiche; alcuni incroci rimangono. Le traiettorie restano guidate, il motore non decide autonomamente i tocchi né genera errori per ritardi; il modello dei cambi animati e la lavagna tattica principale non sono riscritti.

## V0.30.0 – Player Intelligence & Coach Mode
- Caratteristiche individuali (10 valori da 0 a 100) di titolari, riserve e liberi di entrambe le squadre. Valori iniziali per ruolo, salvataggio locale e backup JSON. Aprire Squadre e rosa > Caratteristiche atleti, oppure la preparazione della partita. I valori sono associati alla voce di rosa, ruolo, nome e numero: cambi di identità o riordino delle riserve possono richiedere la riconfigurazione.
- La partita seleziona scenari effettivamente animati fra candidati, pesati secondo forza della formazione, caratteristiche dei giocatori coinvolti e preferenze tattiche. Il vincitore non viene sovrascritto dopo la generazione. Ricevitore e alcuni attaccanti delle estensioni casuali dipendono anche dai valori individuali.
- Stanchezza individuale progressiva: carico dai contatti e durata dello scambio, resistenza, recupero in panchina, tra set e durante time-out. Le percentuali sono un modello didattico, non dati fisiologici.
- Modalità Allenatore: scelta indipendente del servizio (auto, float, salto, dal basso), preferenza d'attacco (auto, banda, centro, opposto) e stile di attacco. Preferenze non vincolanti se incompatibili con i ruoli disponibili. Due time-out per set per squadra, pausa gestita dall'utente, recupero simulato, cambi automatici facoltativi per stanchezza tra punti, usando i vincoli delle sostituzioni esistenti.
- Test Chromium: 60 punti consecutivi con servizio selezionato rispettato, nessun contatto vietato al libero rilevato nei campioni e punteggio coerente con lo scenario. 200 scambi di sensibilità (100 con squadra a 30 contro 60, 100 a 90 contro 60): 7 e 89 vittorie rispettivamente, senza fatica cumulativa e con seed fisso. Test di cambio automatico, limite time-out e reset al nuovo set, backup JSON e UI a 390×844, 844×390 e 1366×768.
- Limiti: non è un agente autonomo in tempo reale; gli scenari sono guidati. I valori di rapidità/elevazione influenzano la forza stimata, non direttamente la cinematica. Non si simulano tutti gli errori arbitrali, né i ritardi reali di contatto, né il doppio cambio. Time-out senza cronometro ufficiale. Nessuna calibrazione su statistiche agonistiche.


## V0.30.0 · Statistics & Academy

- Durante le partite casuali: Storico con tutti gli scambi conclusi, filtri per set e vincitore, replay degli scambi originali e stella per salvarli. Si può segnare anche uno scambio in corso: viene salvato alla conclusione.
- Punti salvati: accesso dedicato nella home, note modificabili, esportazione e importazione JSON (formato versione 1, deduplicazione per ID). I preferiti sono salvati separatamente in localStorage; il normale backup della squadra non li comprende. Lo storico non salvato rimane disponibile per la partita corrente o l'ultima partita nella sessione.
- Il replay è isolato dalla partita: conserva i fotogrammi, le formazioni, gli atleti, le rotazioni e l'altezza della rete; nessuna assegnazione aggiuntiva di punti. La partita rimane in pausa quando si torna dallo storico.
- Statistiche derivate dagli eventi del simulatore, attribuzione dei punti individuali quando identificabile, rotazioni, mappa delle cadute, cambi e rimpiazzi visibili; CSV con statistiche individuali. Quattro domande aggiuntive per il quiz.
- Test: 32 punti archiviati, validazione di tutti i record, verifica dello stato partita prima/dopo replay, salvataggi/importazione/note con memoria locale simulata e UI a 390x844, 844x390 e 1366x768. Il browser di test blocca la navigazione reale: persistenza dopo un vero riavvio e PWA pubblicata da verificare.
- Limiti: statistiche didattiche legate agli scenari guidati; non sono un referto federale o dati di atleti reali. Lo spazio dei preferiti dipende dalla quota del browser; esportare periodicamente il JSON.


## V0.30.0 — Quality beta
- Scia del pallone calcolata dalla traiettoria analitica, senza ricampionare i movimenti degli atleti.
- Replay finale disponibile, ripristino velocità e filtri, pausa in background.
- Validazione più rigorosa dei punti salvati e importati, protezione CSV dalle formule.
- Errori in rete e fuori attribuiti all’ultimo contatto effettivo.
- Cache PWA coerente per release.
- Il motore resta guidato: non è una certificazione arbitrale o biomeccanica.

### Controlli di questa release
- 32 punti generati e archiviati, replay con confronto dello stato, importazione, note e tre viewport.
- 72 configurazioni dello scenario attacco in rete (36 rotazioni × 2 altezze rete).
- 80 partite complete con esiti deterministici forniti al motore di punteggio: 10.966 punti. Test logico, non animazioni complete.
- 8 varianti di archivio malformato respinte.
- 300 campioni di traiettoria: differenza massima 0 fra campionamento completo e analitico.
- Prova end-to-end estesa di partita completa non conclusa entro il limite di esecuzione. PWA offline reale e prestazioni su smartphone fisico ancora da verificare.
- Non pubblicata.


## V0.31.0 – Quality RC
- Profili grafici, indicatore FPS, audio sintetico facoltativo, guida rapida.
- Rifinitura dei contatti mano-pallone con vincolo di portata e lato rete; ottimizzazione del campionamento dei salti.
- Uscita fullscreen e pausa in background; marker solo dopo la caduta.
- Consultare COLLAUDO.md prima della pubblicazione. Il motore resta guidato e le regole non sono integralmente arbitrate.


## V0.32.0 — Technique & Controls
- In modalità scenari e lavagna libera la formazione include il libero già rimpiazzato; l'animazione dei cambi è riservata alla partita e ai suoi replay registrati.
- Caratteristiche atleti: mano dominante (destro/mancino); i profili dei precedenti backup sono destri per default.
- Academy Tecnica 3D: sette fondamentali, vista ruotabile, fasi, timeline e velocità. Modello didattico, non ricostruzione biomeccanica.
- Coach: soglia energia configurabile, disponibilità riserve visibile, valutazione dei cambi anche prima dell'avvio del punto successivo.
- Migliorata la gerarchia e spaziatura dei comandi della partita.
- Verifiche mirate Chromium: 3 risoluzioni, 7 fondamentali, 6 rotazioni in modalità studio, rimpiazzo in partita, profilo mancino e importazione/validazione stato, cambi automatici su entrambe le squadre con riserva e fatica imposta dal test; 1 punto archiviato. Non è stato ripetuto l'intero collaudo V0.31.0 né verificato offline su HTTPS.


## V0.33.0 – Manual Subs & Motion
- Cambi manuali prenotabili durante il punto; pannello aperto a gioco fermo. Due squadre selezionabili, più posti cambiabili nella stessa pausa, limite 8/set, rientro e associazione titolare-riserva. Una riserva dello stesso ruolo deve essere presente nella rosa. Cambio automatico valutato alla ripartenza, con priorità ai cambi manuali.
- Rincorsa, chiusura, distensione, flessione degli arti in volo e ammortizzazione riviste, con postura del busto e mano dominante. Tecnica 3D: battuta in salto con gesto dedicato, traiettoria dimostrativa del lancio, appoggio della battuta dal basso.
- Test: 1414 pose di 7 fondamentali per entrambe le mani; lunghezze braccia costanti; 14 contatti Academy invariati rispetto alla V0.32.0 per distanza mano-pallone; 3 sostituzioni in un intervallo reale di test browser, replay originale valido e 3 ingressi nel successivo scambio. Test controllato su cambi automatici, limite, rientro e assenza riserve.
- Limiti: modello procedurale, non motion capture; scambi guidati; cambi fra ruoli identici, non doppio cambio palleggiatore-opposto; offline e test sul dispositivo reale da eseguire.


## V0.34.0 – Academy Motion Lab
- Ricostruzione indipendente di quattro gesti Academy: schiacciata, float da fermo, battuta in salto, dal basso. Pose articolari, appoggi dei piedi, rotazioni del busto/bacino, mani, lancio e volo fisico.
- Riquadro laterale con volo e rimbalzo; modello 3D classico a superfici.
- Motore partita e altri tre fondamentali Academy invariati.
- Ricerca e limiti: RICERCA_TECNICA.md. Collaudo: COLLAUDO.md.


## V0.35.0 – Academy Front & Motion
- Bagher, palleggio e muro ricostruiti nel nuovo motore Academy: asse +Y davanti all'atleta, traiettoria in ingresso frontale, contatti distinti, gravità e rimbalzi dopo il colpo.
- Bagher con mani unite e contatto sugli avambracci; palleggio con mani aperte sopra la fronte; muro con rete da 2,43 m e contatto oltre il piano della rete.
- Maglia con inserto frontale e numero 07 sul dorso, dettagli del volto e indicatore DAVANTI sul terreno. Numero dimostrativo. Visuali frontale, laterale, posteriore, 3/4, zoom a tre livelli e rotellina.
- 5.894 pose verificate; 14 traiettorie; 680 campioni delle quattro tecniche approvate identici alla versione 0.34.0 per coordinate articolari e palla. Verifica UI Chromium su 390×844, 844×390 e 1366×768; cambio lingua e timeline.
- Test geometrici, non validazione biomeccanica. Il palleggio è un esempio frontale, non una rappresentazione di ogni possibile alzata. Fisica in ingresso balistica, uscita con resistenza e rimbalzi semplificati; velocità di uscita parametrica. Motore della partita non modificato.
- Riferimenti: https://usavolleyball.org/resource/stop-teaching-passing/ e https://usavolleyball.org/resource/staying-square-to-the-volleyball-net-while-blocking-five-steps/
- Pubblicazione GitHub e PWA offline ancora da verificare.

## V0.36.0 — Camera & Yellow-Blue Ball
- Corretto il riferimento della camera Academy: fronte +Y, asse orizzontale coerente con la vista, profondità e altezza ordinate nello stesso sistema.
- Zoom centrato verticalmente sull'atleta, pinch a due dita e transizione al trascinamento con un dito, rotellina, doppio clic/Home per ripristinare, frecce e +/- da tastiera.
- Unico disegno vettoriale originale giallo-blu del pallone: usato in Studio rotazioni (anche export), simulatore 2D/3D, partita, replay e Tecnica 3D (anche indicatore laterale). Nessun asset remoto, nessun logo commerciale. Rotazione grafica Academy conservata; fisica e punteggio invariati.
- Versione precedente collaudata dall'utente: tutti gli esiti OK tranne U01b; F02 offline HTTPS OK.
- 720 angoli verificati, 210 rendering Canvas nativi, gestori di interazione simulati. Verifica UI browser reale non eseguita (app locale non raggiungibile dal browser integrato). Ripetere i test mirati in COLLAUDO.md.
- Cache PWA aggiornata a v0360; nessuna modifica alle chiavi dei dati salvati. Non pubblicata.

## V0.37.0 — Handedness & Ball
- V0.36.0: 10 test utente OK, incluso F02 offline, V05 KO.
- Gli indici anatomici degli arti Academy sono esplicitamente sinistra/destra anche dopo specchiatura. Mano e scarpa dominanti sullo stesso lato; etichette D/S (R/L in inglese) per i gesti a una mano. La camera approvata resta invariata.
- Schiacciata: nuova alzata in entrata, sopra il pavimento e davanti al busto; contatto e traiettoria successiva invariati.
- Battute: transizione continua fra mano guida e lancio, guida della battuta in salto leggermente più avanzata. Ombra della palla sul terreno e profilo laterale esteso al percorso precedente l'impatto.
- 5.894 pose, 1.630 campioni pre-contatto, 6 prove di rilascio, 12 controlli di appoggio, 504 rendering Canvas. Identici 14 impatti e 2.526 campioni di bagher/palleggio/muro rispetto alla V0.36.0.
- Nessun intervento sulle regole, sul rig partita, sul punteggio, sui replay o sulla livrea giallo-blu. Cache v0370; chiavi dei dati salvati invariate.
- Modello procedurale; collaudo browser/smartphone e offline della nuova build da ripetere (COLLAUDO.md). Non pubblicata.

## V0.37.1 — Hotfix Play Academy
- Corretto un errore nell'ombra della palla: ellipse(x,y,rx,ry,rotation,startAngle,endAngle) richiedeva anche startAngle. La chiamata a 6 argomenti poteva interrompere il rendering dalla comparsa della palla.
- Test di regressione del gestore Play con controllo rigoroso delle arità Canvas: V0.37.0 fallisce a t=0,64 s in Schiacciata. Non sono state modificate animazioni, traiettorie, camera o altre sezioni.
- Cache aggiornata a v0371. Non pubblicata. Ripetere FIX01 e i test sospesi (COLLAUDO.md).

## V0.38.0 — Academy Net Reference
- V0.37.1 collaudata integralmente dall'utente (9/9 OK).
- Rimossi D/S sulle mani e freccia DAVANTI. Rete 3D per ogni fondamentale, con rete laterale nel palleggio e distanza corretta dalla linea di fondo nelle battute. Rete di riferimento, non aggiunta di collisioni.
- Campo/Dettaglio: apertura panoramica per battute e bagher, dettaglio per i gesti vicini; riferimento laterale persistente. Nessuna modifica a pose/traiettorie/camera orbitale o motore partita.
- 42 cicli Play, 2.268 fotogrammi, 560 rendering e 1.120 verifiche degli estremi della rete; controlli Canvas rigorosi e test dei comandi. Browser fisico/FPS/offline nuova versione da ricollaudare.
- Cache v0380; non pubblicata.
