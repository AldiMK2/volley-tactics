# Volley Tactics V0.34.0 — Ricerca tecnica e biomeccanica
© 2026 AldiMK2 | 16 dicembre 2026

## Obiettivo
Il collaudo V0.33.0 ha dato 9 OK, 3 KO (T01 schiacciata, T02 battute, T03 arti in partita), 1 non eseguito (F02). La priorità è Academy: il motore precedente interpolava il gesto di partita e un volo illustrativo del pallone, invece di usare fasi articolari e una traiettoria fisica separate. Questa versione ricostruisce schiacciata, float da fermo, battuta in salto con topspin e battuta dal basso; bagher, palleggio, muro e partite conservano il motore precedente.

## Fonti consultate e implicazioni
- Wagner et al. (2009), *Kinematic analysis of volleyball spike jump*, https://pubmed.ncbi.nlm.nih.gov/19585402/ — misure 3D e piattaforma di forza su 16 giocatori: velocità orizzontale, abbassamento del centro di massa, estensione delle gambe e slancio delle braccia contribuiscono al salto. Le gambe e le braccia non lavorano simmetricamente.
- Reeser et al. (2010), *Upper Limb Biomechanics During the Volleyball Serve and Spike*, https://pmc.ncbi.nlm.nih.gov/articles/PMC3445065/ — distingue rincorsa, stacco, caricamento, accelerazione e accompagnamento; schiacciata e servizio in salto condividono una struttura generale, ma non tutti i parametri. Non usare il gesto di un servizio come copia di tutti gli altri.
- Oliveira et al. (2020), *A systematic review of volleyball spike kinematics*, https://doi.org/10.1177/1747954119899881 — relazione tra velocità del centro di massa e salto, tra velocità di braccio/busto e palla.
- *Kinematic differences between successful and faulty spikes in young volleyball players* (2020), https://pubmed.ncbi.nlm.nih.gov/32965184/ — coordinazione di anca, ginocchio e slancio durante la chiusura.
- *Ball-To-Hand Contact Forces Increase Modeled Shoulder Torques during a Volleyball Spike* (2023), https://pmc.ncbi.nlm.nih.gov/articles/PMC10499142/ — rotazioni e accelerazione della spalla, importanza del contatto mano-palla. La nostra implementazione non stima forze muscolari o carichi articolari.
- *Analysing trunk and arm motion in volleyball jump serve* (2024), https://pubmed.ncbi.nlm.nih.gov/39559849/ — rotazione del bacino e del busto differenziata, anche in funzione della direzione del servizio.
- *Quantifying and analysing the angular momentum in volleyball jump serve* (2024), https://pubmed.ncbi.nlm.nih.gov/39221274/ — equilibrio in fase aerea e contributo della gamba non dominante.
- *An Approach to Quantify the Float Effect of Float Serves in Indoor and Beach Volleyball* (2020), https://pmc.ncbi.nlm.nih.gov/articles/PMC7739636/ — deviazioni irregolari della traiettoria, non una sinusoide geometrica obbligatoria.
- Hong et al. (2020), *Aerodynamic Characteristics of New Volleyball for the 2020 Tokyo Olympics*, https://www.mdpi.com/2076-3417/10/9/3256 — il drag dipende dal tipo di palla, velocità e orientamento dei pannelli. Non esiste un unico coefficiente preciso per tutte le condizioni.
- USA Volleyball, https://usavolleyball.org/resource/five-keys-to-a-wicked-jump-float-serve/ — contatto centrale e mano stabile per ridurre lo spin; jump float distinta dal servizio in salto con topspin.

## Video tecnici da confrontare
Sono state reperite e consultate le descrizioni delle pagine video; non è stata eseguita una riproduzione o un'estrazione fotogramma per fotogramma dei filmati. I riferimenti servono per il collaudo visivo, non costituiscono dati di motion capture.
- AcuSpike, How to Spike a Volleyball (in Slow Motion): https://www.youtube.com/watch?v=FMtUqoxfR50 — coordinazione degli appoggi, slancio, stacco, colpo e atterraggio.
- Sarah Pavan, How to Jump Serve in Volleyball: https://www.youtube.com/watch?v=fJNgYeBJeD8 — lancio, rincorsa, contatto del servizio in salto.
- Drees Performance Training, How to Serve - Volleyball Training: https://www.youtube.com/watch?v=HMkfqL7SbQE — float da fermo, passo opposto, lancio, mano stabile; anche jump float.
- How to Underhand Serve a Volleyball: https://www.youtube.com/watch?v=xBNNxQiR2VI — riferimento per preparazione, oscillazione, contatto dal basso.
- Russ Rose, Jump float/spin serve: https://www.youtube.com/watch?v=hlUwX6mwjoE — distinzione tecnica tra float e topspin.

## Specifiche implementate
Coordinate in metri, tempo in secondi. Sequenze originali parametrizzate; interpolazione cubica monotona delle pose; cinematica inversa con lunghezze 0,34 e 0,30 m per i segmenti delle braccia, 0,46 e 0,46 m per le gambe. Piedi ancorati nelle fasi di appoggio, traiettorie del piede durante lo swing, correzione della quota del bacino per evitare un allungamento artificiale. Rotazioni di bacino e spalle separate; salto balistico tra 1,35 s e 2,15 s con gravità 9,81 m/s²; piedi in volo con flessione. Modello destro riflesso per mancino. Rendering di superfici tridimensionali a bassa complessità, mani e dita schematiche, testa orientata verso l'azione.

Il centro della palla al contatto viene ricavato dalla posa della mano (raggio 0,105 m). Il lancio balistico del servizio è continuo tra rilascio e contatto; il lancio in salto è più alto e anticipato rispetto a float e servizio dal basso. La traiettoria dopo il colpo è integrata a 240 Hz con gravità, resistenza aerodinamica quadratica, termine Magnus semplificato, forzante laterale variabile per la float e rimbalzi con restituzione approssimata. La vista del volo è laterale: lo spostamento laterale della float è visibile nella scena principale finché la palla è in campo visivo. Il riferimento della rete nel riquadro non costituisce un nuovo motore di collisione con la rete.

Parametri illustrativi, non misurati: massa 0,27 kg, Cd 0,22 per float e 0,30 per gli altri colpi; restituzione verticale 0,68; spin iniziale 7/9/0,25/1,3 giri/s per schiacciata/salto/float/dal basso. La velocità dopo il colpo è assegnata dalla configurazione, non derivata dalla forza della mano. Non esiste ancora simulazione dei muscoli, delle forze di reazione a terra, dei limiti anatomici di tutte le articolazioni o dell'interazione deformabile palla-mano. Nessuna validazione biomeccanica.

## Verifiche eseguite
- 3368 pose (4 gesti × 2 mani × 421 tempi), con segmenti di lunghezza costante a precisione numerica, piedi raggiungibili dai segmenti delle gambe e riflessione coerente; continuità numerica dei lanci e del contatto.
- Volo integrato: tutti gli 8 voli (4 × 2 mani) toccano il terreno, senza campioni al di sotto del raggio della palla; per i 4 esempi destri controllo della quota al passaggio della rete da 2,43 m superato nei campioni temporali (considerato anche il raggio), non prova di collisione continua.
- Interfaccia Chromium 390×844, 844×390, 1366×768; cambio mano, selettori, timeline di 4,2 s per i quattro gesti, ritorno agli altri gesti da 2,5 s e riproduzione. Nessun errore JavaScript osservato nei test mirati. Non ripetuto l'intero collaudo della partita; non testato FPS sul telefono reale.

## Passo successivo: misurare movimenti umani
SportsPose (DTU, https://orbit.dtu.dk/en/datasets/the-sportspose-dataset/) include movimenti sportivi 3D ma è soggetto a licenza accademica specifica (https://christianingwersen.github.io/SportsPose/download.html). Non è stato scaricato né incorporato; controllare i diritti prima della pubblicazione. Una via praticabile è acquisire filmati propri, con consenso degli atleti, inquadratura laterale e frontale sincronizzate, corpo e palla interamente visibili, riferimento metrico, 60–120 fps. Annotare stacco, atterraggio, appoggi, rilascio, contatto, articolazioni e centro della palla; ricostruire coordinate 3D, verificare gli errori rispetto ai fotogrammi, e trasferire le sequenze allo scheletro. Conservare il motore precedente nelle partite fino a quando i nuovi gesti sono validati in condizioni variabili. Poi ricostruire bagher, palleggio, muro, recuperi difensivi.
