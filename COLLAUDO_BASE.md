# Volley Tactics V0.31.0 | Collaudo pre-1.0

© 2026 AldiMK2. Tutti i diritti riservati.

## Preparazione

1. Esporta i backup delle squadre e dei punti salvati dalla versione che utilizzi normalmente.
2. Estrai lo ZIP in una nuova cartella. Non sostituire ancora i file sul repository GitHub.
3. Apri CMD nella cartella estratta e avvia `python -m http.server 8080` (oppure `py -m http.server 8080`). Sul PC apri `http://localhost:8080/`.
4. Sul PC esegui `ipconfig`, individua l'IPv4 della scheda di rete utilizzata e dal Samsung, sulla stessa rete Wi-Fi, apri `http://IP_DEL_PC:8080/`. Se necessario autorizza Python nel firewall per le reti private. Chiudi il server con Ctrl+C al termine.
5. Il server HTTP in LAN permette di provare il gioco, non la PWA offline sul telefono. Per quest'ultima serve una pubblicazione di test HTTPS separata dalla versione pubblica, oppure un ambiente HTTPS valido.

Segna ogni test come OK, KO, oppure N/E (non eseguito). Non considerare superato un test non eseguito. Per ogni KO salva uno screenshot o un punto nei preferiti quando possibile.

## A. Avvio, grafica e accessibilità

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| A01 | Apri la Home sul PC e sul Samsung | V0.31.0, icona nuova e copyright AldiMK2; nessun errore all'avvio | |
| A02 | Apri tutti gli accessi della Home; prova Guida rapida, Avanti/Indietro e Apri modalità | Le schermate si aprono correttamente; la guida non blocca l'utilizzo | |
| A03 | Passa IT → EN → IT nella Home, nel 3D e nelle Opzioni | Comandi nuovi tradotti; nessun pulsante perso; annota eventuali testi rimasti in italiano | |
| A04 | Ruota il Samsung in verticale e in orizzontale, anche in fullscreen | Campo utilizzabile; Play, Opzioni e chiusura sempre raggiungibili | |
| A05 | Ruota la telecamera, fai pinch/zoom, sposta con due dita, centra e cambia visuale | Movimento coerente; nessun salto del punteggio o della timeline | |
| A06 | Esci da fullscreen col pulsante e, su PC, con Esc | Layout e pulsante tornano allo stato corretto | |

## B. Lavagne e squadre

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| B01 | Lavagna 2D: scegli P1, P6, P5, P4, P3, P2 e prova le fasi | Ruoli e rotazioni comprensibili; timeline trascinabile in entrambe le direzioni | |
| B02 | Modifica una posizione 2D, cambia fase e ritorna, riapri la pagina | Modifica mantenuta nella fase corretta | |
| B03 | Lavagna libera 3D: sposta un atleta di ogni squadra, salva, chiudi e riapri | Posizioni conservate; nessun avvio accidentale della simulazione | |
| B04 | Personalizza titolari, riserve, liberi, nomi, numeri e colori di entrambe le squadre | Nomi e ruoli riconoscibili, libero con divisa distinta | |
| B05 | Esporta il backup JSON delle squadre e importalo in un profilo di test separato | Rosa, schemi e caratteristiche recuperati; non sovrascrivere i dati originali senza backup | |

## C. Regole, rotazioni e movimenti (priorità alta)

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| C01 | Scenari: P1/P1, P6/P3, P5/P2, P4/P4, P3/P6, P2/P5; usa vista dall'alto | Due squadre coerenti, sei giocatori per lato durante lo scambio, battitore in zona di servizio | |
| C02 | In Opzioni attiva Vincoli; riproduci una battuta in slow motion | Ricevitori in ordine durante l'attesa; svincolo durante l'esecuzione, non durante la preparazione | |
| C03 | Osserva il palleggiatore dietro mentre penetra e gli scambi C/S/O durante il servizio | Raggiunge il proprio lato della rete; nessun muro o attacco irregolare del palleggiatore di seconda linea | |
| C04 | Osserva il libero su più giri, incluso il centrale che raggiunge zona 1 e deve battere | Il centrale rientra per battere, il libero non batte né mura; annota eventuali rimpiazzi irregolari | |
| C05 | In partita osserva almeno 10 cambi palla | Ruota solo chi riconquista il servizio; P di entrambe aggiornate; il battitore cambia di conseguenza | |
| C06 | A punto fermo effettua un cambio di riserva, poi il rientro; verifica il contatore | Cambi ordinari conteggiati, rimpiazzi libero esclusi; blocco a punto in corso e al limite del set | |
| C07 | Prova primo tempo, pipe, opposto da zona 1, attacco in banda | Stacco da seconda linea dietro i 3 m quando richiesto; rincorse plausibili | |
| C08 | Osserva scambi rapidi a 0,35× e poi a 1× | Niente attraversamenti evidenti della rete o compagni che si compenetrano; segnala gli incroci residui | |
| C09 | Prova ricezioni a 2/3/4/5 e i due sistemi difensivi | Disposizioni diverse, ricevitore tra quelli incaricati | |
| C10 | Prova Attacco in rete, Attacco fuori, Mani fuori, Muro punto e Ace | Esito coerente con quello visibile e con il lato che guadagna il punto | |

## D. Animazioni, effetti e fluidità

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| D01 | In Scenari, seleziona il gesto Schiacciata; osserva da vicino a 0,20× | La mano arriva vicino alla superficie della palla al colpo; niente allungamento innaturale o attraversamento rete | |
| D02 | Ripeti per Alzata, Battuta e Muro | Contatti credibili, mani vicine alla palla; segnala stacchi o pose innaturali | |
| D03 | Effetti ON, confronta muro punto con muro senza tocco | L'onda compare soltanto ai contatti effettivi; effetto più leggero sul muro | |
| D04 | Prova float, salto, dal basso, con effetti ON/OFF | Intensità grafiche diverse; float con movimento flottante; OFF disattiva gli effetti | |
| D05 | Osserva il punto di caduta e fai seek prima e dopo | Marcatore assente in volo; compare alla caduta, non prima | |
| D06 | Opzioni → Qualità e audio: attiva FPS e confronta Automatica, Leggera, Alta per 30 s nello stesso scenario | Leggera riduce il carico grafico; punteggio e simulazione invariati. Registra FPS e sensazione di fluidità | |
| D07 | Audio ON: play, pausa, seek, replay, poi OFF | Suoni sintetici solo al contatto o conclusione durante Play; nessun suono anticipato o dopo seek; OFF silenzioso | |
| D08 | Durante Play passa a un'altra app per 15 secondi e torna | Simulazione in pausa, nessun avanzamento mentre è in background | |
| D09 | Prova 0,20×, 0,50×, 1×, 1,33× e 2× | Velocità diversa ma stessi esiti e contatti; a 1× ritmo credibile | |

## E. Partita, allenatore, statistiche e replay

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| E01 | Partita casuale: durante lo scambio controlla HUD e timeline | Nessuna durata residua, barra di avanzamento o punto di caduta anticipato | |
| E02 | Segna con ☆ mentre il punto è in corso; aspetta la conclusione | Punto salvato una volta e disponibile nella raccolta | |
| E03 | Dopo 10 punti apri Storico, filtra per set, scegli un vecchio punto | Replay originale con ruoli, punteggio e rotazioni dell'epoca | |
| E04 | Esci dal replay e ritorna alla partita | Punteggio, rotazioni, stanchezza e sostituzioni invariati | |
| E05 | Prova un time-out a gioco fermo; richiedine un terzo nel set | Due utilizzabili, il terzo bloccato; nessun punto aggiunto dal time-out | |
| E06 | Con riserve configurate, attiva cambi automatici e osserva una partita lunga | Cambi solo a gioco fermo, contatori coerenti; nessun atleta duplicato | |
| E07 | Gioca almeno un set completo, poi una partita al meglio dei 5 set | Set a 25 e tie-break a 15 con scarto minimo di due, conclusione dopo 3 set vinti; nessun punteggio doppio | |
| E08 | Apri Statistiche dopo 10 punti e dopo il set | Totale punti squadra = numero di scambi; statistiche individuali plausibili | |
| E09 | Rivedi l'ultimo punto di una partita finita | Replay disponibile, punteggio finale immutato | |
| E10 | Crea una nota a un punto salvato, esporta JSON, ricarica la pagina, importa lo stesso file | Nota mantenuta; nessun duplicato; il replay resta utilizzabile | |
| E11 | Prova a importare un JSON volutamente non valido, es. `{}` | File respinto senza cancellare i punti già salvati | |
| E12 | Esporta PNG del campo, schemi, CSV statistiche e JSON | File apribili, contenuti leggibili; CSV con accenti e colonne corretti | |
| E13 | Completa un quiz e passa a un'altra modalità | Risposte e punteggio coerenti; nessun blocco della navigazione | |

## F. PWA e persistenza (richiede HTTPS per offline su mobile)

| ID | Azione | Risultato atteso | Esito |
|---|---|---|---|
| F01 | Riapri il sito di test nello stesso browser dopo chiusura completa | Squadre e punti salvati persistono; storico sessione non necessariamente persistente | |
| F02 | Su un indirizzo HTTPS di test, installa la PWA, caricala online, poi prova modalità aereo | Home, lavagne, scenari e replay salvati si aprono senza rete | |
| F03 | Aggiorna una vecchia beta in ambiente HTTPS di test, chiudi e riapri | Nuova versione e icona, niente mescolanza di file; backup e preferiti mantenuti | |

## Come segnalare un problema

- Test: es. C08
- Versione: V0.31.0
- Dispositivo / browser: es. Samsung Galaxy S26 Ultra, Chrome
- Rotazioni: P6 / P2
- Scenario o numero punto: ...
- Visuale / velocità / grafica: ...
- Atteso: ...
- Osservato: ...
- Riproducibile: sempre / a volte / una volta
- Allegato: screenshot, breve video o JSON del punto salvato

## Criteri di rilascio

- Tutti i test di priorità alta superati, nessuna perdita di dati o blocco, nessun punteggio incoerente.
- Almeno una partita completa osservata sul Samsung; prove di fluidità in verticale e orizzontale.
- Persistenza e aggiornamento PWA verificati in HTTPS.
- Gli eventuali KO su regole, rimpiazzi, movimenti e sincronizzazione devono essere corretti oppure esplicitamente documentati come limiti della beta.
- La completa conformità regolamentare e l'autonomia in tempo reale degli atleti non sono ancora certificate.
