# Volley Tactics V0.38.0 — Academy Net Reference
© 2026 AldiMK2

## Stato di partenza
V0.37.1: tutti i 9 test utente OK, incluso FIX01 (riproduzione) e F02 (offline).
Richiesta: rimuovere i contrassegni D/S delle mani e la freccia DAVANTI; usare la rete come riferimento in ogni gesto Academy.

## Novità
- Nessuna lettera/linea di richiamo delle mani, nessuna freccia DAVANTI: colori dei lati anatomici conservati.
- Rete 3D con maglie, nastro superiore e pali per tutti i sette fondamentali. Rete a 2,43 m come nel precedente modello del muro; posizione adatta al gesto illustrato, senza modificare le traiettorie approvate.
- Nelle tre battute la rete è a 9 m dalla linea di fondo; nel bagher è più lontana (ricezione in seconda linea); nel palleggio in avanti è laterale e parallela alla direzione dell'alzata.
- Vista Campo / Dettaglio: per battute e bagher apertura iniziale in Campo, per schiacciata, palleggio e muro in Dettaglio. Il riquadro di profilo indica la rete anche se fuori dall'inquadratura principale. Campo inquadra atleta e rete, non tutto il campo da gioco.
- Camera orbitale e modello fisico conservati; rete dimostrativa, non un nuovo sistema di collisioni o arbitraggio.

## Collaudo
| ID | Procedura | Risultato atteso | Esito |
|---|---|---|---|
| N01 | Apri Schiacciata e alterna Destro/Mancino. | Nessuna D/S, linea di richiamo o freccia DAVANTI; colori dominanti ancora coerenti. | |
| N02 | Apri schiacciata, muro e palleggio; ruota la camera. | Rete tridimensionale coerente con i gesti; palleggio con rete a lato. | |
| N03 | Apri ogni battuta e il bagher. | Vista Campo iniziale: atleta e rete inclusi. Nelle battute la linea di fondo è distinta dalla rete. | |
| N04 | Premi Campo/Dettaglio, prova tutte le visuali, zoom, pinch e doppio clic. | Vista panoramica e ravvicinata utilizzabili; rete resta nel mondo 3D; doppio clic torna al dettaglio. | |
| N05 | Play completo di tutti i gesti, entrambe le mani; almeno un gesto anche in Campo. | L'atleta non scompare, palla e movimenti approvati invariati. | |
| R01 | Prova Studio, partita e replay. | Funzioni precedenti e pallone giallo-blu conservati. | |
| F02 | Pubblica V0.38.0 via HTTPS, verifica versione nel footer, riapri offline. | Avvio e Tecnica 3D funzionano offline. | |

## Verifiche svolte
- 28 riproduzioni complete in Dettaglio (7 gesti × 2 mani × 2 dimensioni/DPR): 1.512 fotogrammi.
- 14 riproduzioni complete in Campo: 756 fotogrammi.
- Canvas con controllo delle arità delle chiamate grafiche per prevenire il guasto V0.37.0; presenza del corpo verificata per ciascun fotogramma.
- 560 rendering di controllo con più gesti, mani, viste, modalità e istanti; 1.120 verifiche di proiezione degli estremi della rete in Campo a 1×.
- Test di selezione dei 7 gesti, cambio mano, 14 commutazioni Campo/Dettaglio, ripristino.
- Confronto sorgente: nessuna modifica al codice fisico Academy, al proiettore orbitale o al rendering della partita; modifiche limitate alla scena di Tecnica 3D e ai suoi controlli. Service worker v0380.
- Sintassi JavaScript verificata con Node. Controllate anche le anteprime native.
- Il test usa Canvas nativo e DOM simulato: il browser sul dispositivo fisico, FPS e nuova cache offline restano da verificare. Non pubblicata.
