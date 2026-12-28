# ADL CAM · Registro delle versioni

Tutte le novità, versione per versione, dalla più recente alla prima.

## Versione 0.4.51 · 29/12/2026

- Assistente AI: la riga «Stato delle chiavi» scrive accanto a ogni servizio se la chiave è salvata o manca.
- Chiave AI in comune: se ADL CAM o MillDeck non hanno ancora una chiave salvata, usano quella già salvata nell'altro programma sullo stesso computer. Appena si salva o si toglie una chiave in un programma, quel programma tiene la sua.
- Modello 3D: la foto mandata a Tripo o Rodin usa ogni volta un file temporaneo diverso, così due richieste insieme non si disturbano.

## Versione 0.4.50 · 28/12/2026

- Libreria dei materiali: la colonna del grezzo è più compatta (immagine più bassa, misure su due colonne). Con Parallelepipedo, Tondo e Lastra la finestra resta uguale, senza barra di scorrimento e senza salti quando si cambia forma.

## Versione 0.4.49 · 28/12/2026

- Rilievo da foto con l'AI: nella finestra «Rilievo da immagine» il nuovo interruttore «Stima la profondità della foto con l'AI» capisce cosa è vicino e cosa è lontano (un volto, un animale, un oggetto) e lo rende in rilievo. La rete Depth Anything V2 Small è installata col programma e calcola sul processore, senza internet e senza Python; anche «Prepara immagine» › Mappa di profondità la usa direttamente.
- Aggiunta «Modello 3D da frase o da foto»: tre servizi online, Meshy, Tripo e Rodin, ognuno con la sua chiave e un piano a pagamento; con Rodin si sceglie anche il livello di dettaglio. Il servizio si chiama solo quando si preme «Crea».
- Le aggiunte sono sempre disponibili nel menu «Aggiunte»: in Impostazioni non ci sono più le caselle per accenderle.
- Finestre rifatte con un'immagine, una frase che spiega a cosa servono e i passi da seguire: Ingranaggi, Puzzle, Immagine da frase, Testi avanzati, Codici e serie, Fogli, Aggiorna da file, Foto per posizionare, Comandi da riga, Progetti pronti, Disponi pezzi e PCB › Nuova scheda.
- PCB › Nuova scheda: la scelta del riferimento per girare la scheda (spine nei fori, staffa ad angolo, secondo zero nell'angolo opposto) si vede con immagini 3D; le spiegazioni lunghe compaiono passando sopra le voci.
- Libreria frese: nuovo pulsante «Dalla scatola…». Scrivi quello che c'è sulla scatoletta (marca, codice, tipo, diametro o angolo, gambo, lunghezza di taglio): il programma trova la scheda giusta nella libreria oppure ne prepara una nuova partendo dalla fresa più simile.
- Macro: tre nuove macro (testi, svuota forme chiuse, sgrossa grande e ripassa piccolo) e ogni macro ha la sua immagine.
- Impostazioni del programma più larghe: il riquadro dell'assistente AI mostra quali servizi sono pronti e i tre passi per collegarne uno.
- Materiali: 21 immagini nuove per barre tonde, blocchi e piastre.

## Versione 0.4.48 · 28/12/2026

- Nuovo menu «Aggiunte» nella barra degli strumenti: raccoglie strumenti in più che preparano disegni, modelli o immagini. Ogni aggiunta si accende o si spegne in Impostazioni del programma (⚙) › Aggiunte.
- Aggiunta «Ingranaggi»: disegna una ruota dentata a evolvente, o una coppia già ingranata, da modulo, numero di denti, angolo di pressione, gioco e foro. Mostra diametro primitivo, esterno e di fondo, interasse e rapporto, e avvisa se i denti sono sottotagliati o se il vano è più stretto della fresa.
- Aggiunta «Puzzle»: disegna un puzzle con il numero di tessere e la forma degli incastri scelti, col bordo esterno. Dice la fresa più grossa che passa nel collo degli incastri; «Cambia disegno» crea una variante nuova.
- Aggiunta «Immagine da frase»: scrivi cosa vuoi e ChatGPT o Grok disegnano l'immagine, con la chiave già salvata nell'assistente AI. Stili: linee per vettorizzare, sagoma piena, rilievo in grigi o libero. L'immagine si apre nel progetto come una foto, pronta per Vettorizza, Rilievo da immagine o Laser immagine. Il servizio si chiama solo col pulsante «Disegna» e fa pagare ogni immagine.
- Aggiunta «Modello 3D da frase o da foto»: il servizio Meshy crea un modello 3D da una frase o da un'immagine del progetto e il file STL si apre come un modello, pronto per le lavorazioni 3D. Serve una chiave di Meshy con piano a pagamento, salvata cifrata sul computer; parte spenta e si accende in Impostazioni › Aggiunte.
- Le aggiunte non creano file NC e non mandano niente alla macchina: i disegni e i modelli si lavorano con le lavorazioni di sempre.

## Versione 0.4.47 · 27/12/2026

- Impostazioni del programma (⚙): nuova voce «Dimensione interfaccia» con Automatica, 100 %, 125 % e 150 %. Automatica rimpicciolisce la finestra solo sugli schermi piccoli; con 125 % o 150 % testi e pulsanti diventano più grandi, comodo sui portatili e sui monitor da 14 pollici. La scelta si applica subito e resta anche alla riapertura.

## Versione 0.4.46 · 27/12/2026

- Assistente AI: nella Configurazione AI si sceglie il servizio (Claude, ChatGPT, Grok, DeepSeek oppure «Altro compatibile», per esempio un modello locale con Ollama). Ogni servizio ricorda la sua chiave, il suo modello e il suo indirizzo.
- Assistente AI: la tendina «Modello» legge l'elenco dei modelli direttamente dal servizio; c'è anche «Scrivi a mano…» e «Aggiorna elenco».
- Assistente AI: «Prova collegamento» dice subito se funziona o il motivo (chiave, credito, indirizzo, modello, rete); sotto la chiave compare il collegamento «Dove crearla».
- Controllo automatico: quando l'assistente cambia percorsi o valori, il programma ricalcola e legge il certificato di precisione; se qualcosa non va lo scrive in rosso nel pannello dell'assistente.
- Barra in alto: nuovo riquadro «File aperto» con separatore rosso, il nome del progetto si legge meglio; il pallino arancione indica modifiche non salvate.
- Libero 4 assi: nuove icone 3D per scegliere la faccia da lavorare (Sopra, Sotto, Davanti, Dietro, Angolo), con la faccia scelta in rosso e la freccia della rotazione.
- Manuale: nuovo pulsante «Manuale» in basso, accanto a «Licenze». Apre il manuale di ADL CAM dentro il programma, anche senza internet: 5 capitoli (introduzione, lavorazioni 2D, lavorazioni 3D, rotativo laser e PCB, simulazione e file NC) con le foto delle finestre, in 5 lingue.

## Versione 0.4.45 · 26/12/2026

- Progetti recenti: all'avvio, nella finestra della scelta del lavoro, ci sono gli ultimi 10 progetti aperti o salvati; un clic li riapre. Un progetto che non c'è più viene tolto dall'elenco.
- Salvataggio automatico: ogni 2 minuti il lavoro non salvato viene copiato a parte. Se il programma si chiude senza salvare, alla riapertura chiede se riprenderlo o scartare la copia.
- Notifiche: la campanella in alto conta gli avvisi non letti e apre l'elenco degli avvisi di questa sessione, con «Mostra tutte» e «Svuota l'elenco».
- Livelli del disegno: nell'elenco «Oggetti» gli oggetti sono raggruppati per livello. Dalla riga del livello si cambiano nome (doppio clic), colore nella vista e visibilità di tutto il livello.
- «Sposta nel livello…» porta gli oggetti scelti in un livello esistente o in uno nuovo.
- Centra su un altro oggetto: nel comando Sposta si scelgono gli oggetti da spostare, si preme «Centra su un altro oggetto» e poi si sceglie, nella vista o nell'elenco, l'oggetto su cui centrarli.
- Misure in cm e m: nei campi in millimetri si può scrivere 2cm (20 mm) o 0,5m (500 mm), anche dentro le espressioni come 1m-20cm.
- PCB da pacchetto ZIP: nella finestra PCB si può scegliere lo ZIP coi file Gerber ed Excellon; tutti i livelli si aprono insieme coi ruoli riconosciuti dal nome. Si leggono anche le cartelle dentro lo ZIP e i fori salvati come .txt.
- Libreria in una cartella condivisa: nella finestra delle frese, «Cartella condivisa…» sceglie una cartella di OneDrive, Google Drive o Dropbox; frese, materiali e «Le mie frese» si salvano lì e sugli altri computer si sceglie la stessa cartella.
- Se due computer cambiano la libreria condivisa insieme, il programma non sovrascrive niente: chiede se tenere quella di questo computer o quella dell'altro.
- Se nella cartella scelta c'è già una libreria di un altro computer si usa quella, e la libreria di prima di questo computer viene messa da parte. «Solo su questo computer» torna alla libreria locale.

## Versione 0.4.44 · 26/12/2026

- Progetti pronti: la finestra ha tre colonne, a sinistra i progetti, al centro le misure e il grezzo, a destra «Come viene» con l'anteprima. Il grezzo viene proposto dal progetto scelto e l'anteprima si aggiorna da sola a ogni modifica.
- Progetti pronti: sotto ogni misura ci sono il valore minimo e massimo ammesso; una misura sbagliata viene spiegata con parole chiare.
- Progetti pronti: la guida «Passo passo» della finestra è stata riscritta, nelle cinque lingue.
- Assistente AI: ogni risposta sta in un riquadro solo, senza riquadri uno dentro l'altro, con una barretta rossa di lato; le parole in grassetto si vedono in grassetto, senza asterischi.
- Assistente AI: a pannello chiuso la riga dove si scrive è più grande e leggibile.

## Versione 0.4.43 · 25/12/2026

- Allineare usando due fori: si clicca un foro sul disegno da spostare e il foro dove deve andare. Con una seconda coppia il disegno viene anche ruotato.
- Allineare due oggetti con dei punti: una coppia sposta, due spostano e ruotano, tre o più correggono anche scala e storto. Viene mostrato l'errore che resta.
- Lato sotto allineato da solo al lato sopra: cerca fori e piazzole tonde dei due lati e i fori del file di foratura, sposta e ruota il lato sotto finché combaciano e dice l'errore che resta. Se non trova una corrispondenza sicura non tocca niente e lo dice.
- Avviso dove la fresa non passa: dopo aver creato i percorsi segna in rosso i punti dove due piste sono più vicine del taglio della fresa più fine del rame, e cerchia i fori che nessuna lavorazione fa.
- Fresa giusta trovata da sola: misura il punto più stretto tra due pezzi di rame, dice quante volte capita e propone la fresa più larga che isola tutta la scheda. «Trova adesso e usala per il rame» la mette come fresa del rame. Cerca tra gli «Utensili posseduti»; se l'elenco è vuoto, tra tutte le frese.
- Frese più fini solo dove serve: dove la fresa del rame non passa aggiunge un passaggio a metà strada con una fresa più fine, solo in quei punti. Si sceglie quante frese in più usare al massimo (da 1 a 3). Dice quanta strada resta dove nemmeno le fini passano.
- Avviso se resta del rame: segna in rosso dove la pulizia doveva togliere il rame e nessuna fresa arriva. Le macchie più piccole della misura scelta non contano.
- «Controlla adesso i percorsi che ci sono» fa i controlli senza ricreare i percorsi.
- Pulizia delle strisce rimaste tra le passate: cerca i baffi di rame rimasti tra un giro e l'altro e aggiunge un percorso che passa solo lì, con la stessa fresa. Le strisce più piccole della misura scelta non contano.
- Metodi di pulizia del rame a scelta: a giri dal bordo, a giri dal centro in fuori, a righe, incrociato, oppure «Prova tutti e tieni il primo che riesce», che tiene il metodo che lascia meno rame.
- Laser sul quarto asse: il disegno scelto viene avvolto sul tondo e inciso o riempito col laser mentre il pezzo gira. Il controllo dice quanti gradi del giro occupa il disegno e la quota di fuoco.
- Scritte avvolte sul cilindro: scritte e disegni vengono avvolti attorno al tondo e incisi con la fresa, sulla linea oppure con la fresa a V. Il controllo dice la quota del fondo dell'incisione.
- Lavorazione di anelli: l'anello sta su una spina nel quarto asse; il motivo scelto si ripete a passi uguali su tutto il giro, così l'incisione chiude senza giunta. Il motivo si adatta al passo o alla larghezza dell'anello, quello che arriva prima. Lo sviluppo del cilindro mostra tutte le ripetizioni prima di creare la lavorazione.
- Controllo delle regole della scheda: tredici controlli sulla faccia aperta, ognuno col suo minimo in mm e il suo interruttore (pista, distanza tra rame e rame, rame dal bordo, anello attorno al foro, spazi più stretti della fresa, fori, asole, serigrafia, maschera). Per ogni errore: il punto, il valore trovato e il minimo. Un clic su una riga porta la vista sul punto; gli errori restano cerchiati in rosso.
- Piste collegate tra i due lati: nelle schede a due lati i pezzi di rame uniti da un foro passante prendono lo stesso colore e lo stesso numero di rete. I pezzi che nessun foro tocca restano in grigio.
- Sformo sul rilievo: le pareti non sono mai più ripide dell'angolo scelto. Si aggiunge materiale ai piedi delle pareti, non se ne toglie mai. Spegnendo, le lavorazioni tornano sul modello di prima.
- Rilievo anche sul retro: unisce due rilievi in un pezzo solo, controlla lo spessore più piccolo che resta, copia le lavorazioni sulla «Faccia sotto» e dice i passi per girare il pezzo.
- Rilievo sul retro, zone sottili: quando i due rilievi non si possono unire, le zone dove lo spessore è sotto il minimo vengono segnate in rosso sul disegno, con la percentuale della superficie. I segni spariscono al controllo seguente o spegnendo la funzione.
- Griglia della sonda fatta dalla scheda: si scelgono colonne e righe sul bordo della scheda; i punti evitano i fori e, se si può, stanno sul rame. Le posizioni X e Y si copiano negli appunti.
- Maschera tolta col laser: il laser apre le piazzole nella maschera al posto della fresa, con potenza, velocità e passate sue.
- Lavoro guidato in più tempi: 1) piste; 2) piazzole, fori e bordo dopo aver steso la maschera a mano; 3) serigrafia col laser. Per ogni tempo dice i passi da fare a mano; «Prepara questo tempo» lascia accesi solo i suoi percorsi.
- Zone vietate: si segnano le staffe con la loro altezza. Dopo il calcolo una finestra dice se un percorso passa in una zona più in basso della staffa; i tratti restano in rosso. A scelta gli spostamenti rapidi vengono alzati sopra la staffa. Spento, il file è quello di prima.
- Cava a T: prima la cava dritta con la fresa piana, poi la fresa a T entra dal bordo del grezzo o da un foro d'ingresso, lavora di lato ed esce da dove è entrata, senza mai salire dentro la cava. Le misure vengono controllate prima di creare le lavorazioni.
- Pezzo a due facce: aggiunge i fori per le spine di riferimento e la loro lavorazione, accende la faccia sotto, specchia a comando i disegni scelti e dice i passi per girare il pezzo.
- Pezzo a due facce, lavorazioni: con «Copia anche le lavorazioni sulla faccia sotto» acceso, le lavorazioni della faccia sopra fatte sui disegni specchiati vengono copiate sulla faccia sotto, già collegate alle copie specchiate. Quelle che usano anche altri disegni non vengono copiate e lo si dice.
- Appoggia sul modello 3D: una tasca, un contorno o un'incisione 2D segue la superficie del modello che sta sotto. Dove il disegno esce dal modello la lavorazione resta alla quota del piano di partenza e lo si dice. Conta il centro della fresa.
- Modello a fette: un modello alto viene tagliato in fette spesse quanto il materiale, messe in fila, con le spine di riferimento a scelta. Ogni fetta è un modello da lavorare.
- Srotola e riavvolgi: un modello tondo del quarto asse si apre in piano per disegnarci sopra; un modello piano si riavvolge sul tondo. Serve un progetto del quarto asse.
- Fogli del progetto: lo stesso progetto tiene più fogli, ognuno col suo grezzo, materiale, disegni e lavorazioni. Si lavora un foglio alla volta; il file NC è quello del foglio in lavoro.
- Lavoro più grande del piano: il disegno viene diviso in riprese, ognuna in un foglio, con i fori per due spine che rimettono il pezzo al posto giusto. La finestra dice che cosa fare a mano a ogni ripresa. Le lavorazioni si aggiungono in ogni foglio.
- Urto di mandrino e pinza: dopo il calcolo dice dove la pinza o il naso del mandrino entrerebbero nel materiale e di quanto. Non cambia il file NC. Le misure di pinza e mandrino si scrivono nella finestra.
- Modanatura: si scelgono una guida e un profilo disegnato di fianco; il profilo viene fatto scorrere lungo la guida. Nascono una sgrossatura con la fresa piana e una finitura con la fresa sferica. Il controllo dice larghezza, profondità, lunghezza e numero di passate.
- Intaglio da schizzo: da una foto o da un modello il programma tira fuori i tratti e crea un disegno con la sua incisione a V. Il controllo dice quanti tratti e quanti millimetri da incidere.
- Deforma: disegni e scritte si deformano tirando 4 angoli, una griglia di 16 punti o un arco sopra e sotto. Se gli angoli si incrociano il programma lo dice e non crea niente. Le immagini non si deformano.
- Stampa e taglia: si danno due segni nel disegno e dove stanno davvero sulla macchina; i disegni vengono spostati e girati perché il taglio cada sulla stampa. Il controllo dice spostamento, rotazione e differenza fra i segni.
- Anteprima della bruciatura: dopo «Calcola i percorsi» mostra il pezzo visto dall'alto, più scuro dove il laser passa più forte, più lento o più volte. I numeri del materiale sono un punto di partenza da aggiustare con un pezzo di prova. Non cambia né il progetto né il file NC.
- Controllo della scheda fresata: dopo «Crea i percorsi della faccia» mostra il rame che resterà e cerca corti, piste interrotte, strettoie e schegge. I punti trovati si possono segnare in rosso sul disegno; non entrano mai nei percorsi.
- Aggiorna da file: quando il disegno cambia, «Rileggi e confronta» dice che cosa è cambiato (pezzi uguali, cambiati, nuovi, tolti, ingombro, lavorazioni da ricalcolare) e «Aggiorna il progetto» mette il disegno nuovo al posto del vecchio con la stessa posizione, rotazione e scala. Le lavorazioni restano. Vale per SVG e DXF.
- Foto per posizionare il disegno: si apre una foto del pezzo fissato (da file o dalla webcam del computer), si segnano quattro punti di cui si conoscono X e Y, e la foto raddrizzata va sotto i disegni come sfondo in scala. Lo sfondo non entra nelle lavorazioni. La precisione dipende dalla foto: prima di tagliare si verifica sulla macchina.
- Comandi da riga: il programma calcola un progetto salvato e scrive il file NC senza aprire la finestra (`--cam-calcola`), oppure ne elenca lavorazioni e frese (`--cam-elenca`). La finestra prepara il comando da copiare. Il comando non si collega alla macchina e non invia niente.
- L'assistente usa tutto il CAM: imposta il progetto, disegna forme e scritte, sposta, ruota, scala e copia gli oggetti, aggiunge e regola le lavorazioni, calcola, legge il risultato, usa le macro e apre gli strumenti del menu di sinistra, dove legge la finestra, scrive nei campi e preme i pulsanti come farebbe la persona.
- Non manda mai niente alla macchina, non la collega, non la avvia e non tocca la chiave API: quei pulsanti li preme solo la persona. Per salvare fa comparire «Salva con nome» e il file lo sceglie la persona.
- Il pannello ha tre altezze, scelte coi tre pulsanti a destra della riga: chiuso (solo la riga dove si scrive), basso (poche righe di risposta), alto (circa un terzo dell'altezza). La vista resta sempre visibile.
- Rilievo con l'AI: con una foto nel progetto, chiedendo per esempio «guarda la foto e fammi il rilievo», l'assistente guarda l'immagine, propone altezza, base, inverti, contrasto e sfumatura, compila la finestra «Rilievo da immagine», fa l'anteprima e crea il modello 3D. Una copia rimpicciolita della foto viene mandata al servizio AI.
- Progetti pronti: nove progetti (targhetta col nome, sottobicchiere, scatolina a incastri, cornice, rosone, portachiavi, insegna, cupola, onde). Si scrivono le misure e la scritta, «Prepara e controlla» mostra il progetto dentro il grezzo e «Crea nel progetto» aggiunge disegni e lavorazioni con le frese di partenza. I tagli del contorno scendono per tutto lo spessore: fissa il pezzo o aggiungi i ponticelli.
- Disponi i pezzi sul foglio: i disegni scelti, con le copie volute, vengono sistemati sul foglio rispettando distanza fra i pezzi, margine dal bordo e rotazioni ammesse. Il controllo dice quanti pezzi stanno e quanto foglio è usato.
- Avanzamento dalla simulazione: dopo il calcolo, la velocità di avanzamento viene alzata dove la fresa lavora poco materiale e abbassata dove ne lavora molto, fra un minimo e un massimo scelti. Spento, il file NC è quello di prima. Vale per i tratti dritti a tre assi.
- Frese: il modello 3D ruotabile ha il rivestimento della fresa vera (iridescente, dorato, collare blu), come nell'immagine della scheda; prima era tutto grigio.
- Frese: la stessa fresa col suo rivestimento si vede nella scheda, nel modello ruotabile, nella simulazione e sul mandrino.
- Libreria utensili: sotto il nome di ogni fresa c'è la riga che distingue le varianti, per esempio «30° · Punta Ø 0,2 mm».
- Scheda tecnica della fresa più completa: angolo totale, semiangolo, diametro della punta, raggio dello spigolo e rivestimento.
- Frese a spirale 3,175 × 42 e 3,175 × 25: il modello 3D ha la lunghezza totale del catalogo (65 e 45 mm).
- Dopo «Salva con nome» il titolo mostra il nome del file salvato, non più «Senza nome».

## Versione 0.4.42 · 24/12/2026

- Guida a pulsanti accesi, dalla foto alla simulazione: il programma accende ogni volta il pulsante da premere (misure del pezzo, file, «Modelli e rilievi», «Rilievo da immagine», anteprima, «Crea rilievo», prima fresa, seconda fresa, «Calcola», simulazione).
- «Passo passo» in cima a ogni finestra delle regolazioni: cinque righe col disegno che dicono cosa fare per quella lavorazione, per tutte e venti le lavorazioni, anche l'incisione a V.
- Con una foto il programma non crea più una lavorazione vuota: apre «Rilievo da immagine».
- «Annulla» nella finestra delle regolazioni toglie la lavorazione appena aggiunta, se è ancora vuota.
- Dopo la sgrossatura la finitura del rilievo nasce già con la fresa tonda.
- Progetti di Makera Studio a due facce: si aprono sulla faccia che ha le lavorazioni, e la finitura 3D con profondità 0 resta accesa e lavora fino al fondo del modello.
- Simulazione: inquadratura sul pezzo, velocità scelta da sola in base alla durata del lavoro, niente ombra sul pezzo.
- Assistente AI: dice a che passo sei e cosa premere, spiega ogni lavorazione, apre «Rilievo da immagine», rifiuta giri, avanzamenti, passate e profondità fuori misura. Non manda niente alla macchina.
- Assistente AI: nella finestra della chiave c'è il pulsante che apre il sito dove si prende.
- Schede: taglio della scheda con una fila di fori al posto della fresa, con distanza tra i fori, distanza dal bordo e punta a scelta.
- Schede a due lati: scelta di come ritrovare la posizione girando la scheda. Spine nei fori, staffa ad angolo con la misura vera del grezzo, oppure secondo zero nell'angolo opposto.
- Schede: bordo calcolato da solo, a rettangolo o seguendo la forma, quando manca il file del bordo.
- Schede: asole e ritagli interni del file del bordo tagliati dalla parte giusta.
- Schede: asole fatte con una fila di fori che si sovrappongono.
- Schede: ponticelli a forellini, da spezzare a mano.
- Schede: terzo foro a chiave, così la scheda girata entra in un verso solo.
- Schede: marcatori d'angolo incisi fuori dalla scheda, col puntino al centro e il giro di controllo a mandrino fermo.
- Schede: segni di riferimento sul rame (tondi, croci o scacchi) con la loro apertura nella maschera.
- Schede: linea di mezzo per le piste sottili, al posto dell'isolamento sui due lati.
- Schede: i tratti in comune tra due giri di isolamento si fresano una volta sola.
- Schede: taglio in più dove due piazzole sono troppo vicine perché la fresa ci passi.
- Schede: file dei fori con le ripetizioni, letti per intero.
- Codici da incidere, sotto «Testo»: QR, Data Matrix, Aztec, PDF417, Code 128, Code 39, Code 93, EAN-13, EAN-8, UPC-A, UPC-E, ITF, Codabar e Telepen, per il laser, l'incisione o il rame di una scheda.
- Copie con dati che cambiano, sotto «Testo»: numeri di serie, date e righe di un elenco messi su ogni copia, in una scritta o in un codice. Servono anche per le targhette da un elenco.
- Ponticelli da una linea: una linea disegnata sopra i tagli mette un ponticello in ogni punto dove li incrocia.
- Griglia di prova del laser più completa: anche intervallo e numero di passate, con i valori incisi accanto.
- Cerchio da tre punti: tocchi tre punti sul bordo e il programma trova il centro.
- Materiale MDF nella libreria, con la sua immagine.
- Laser: pausa all'inizio e alla fine del taglio, per forare il materiale.
- Fori: sosta sul fondo del foro.
- Fori: solo puntatura, per segnare il centro senza forare.
- Fori: puntatura prima della punta.
- Fori: profondità corretta per la punta a cono.
- Fori: diametri portati alle punte che hai, e più file di fori nello stesso lavoro con le punte uguali unite.
- Schede: spessore del biadesivo, così la profondità torna giusta.
- Schede: isolamento solo fuori o solo dentro.
- Schede: distanza dal rame dove la pulizia si ferma.
- Schede: larghezza vera del taglio della punta a V, calcolata da punta, angolo e profondità.
- Schede: ripasso del punto di chiusura, così non resta un baffo.
- Schede: passate in più solo sulle piazzole.
- Schede: tutti i file riconosciuti dal nome, anche maschera, serigrafia e i nomi di Eagle.
- Aria compressa accesa o spenta per ogni lavorazione.
- Asola a misura: da una linea o da due punti, con la larghezza voluta.
- Tutte le funzioni nuove partono spente: spente, il lavoro resta quello di prima.

## Versione 0.4.41 · 24/12/2026

- Macro del CAM: nuovo pulsante «Macro» nella barra in alto, coi lavori pronti. Scegli un lavoro: il programma aggiunge le lavorazioni, sceglie da solo le forme giuste e calcola. Poi ogni lavorazione si apre e si regola come le altre.
- Spiana il pezzo: toglie un velo da tutta la faccia di sopra.
- Taglia fuori il pezzo: taglia lungo il bordo più grande (o le forme scelte) per tutto lo spessore, lasciando i ponticelli che tengono fermo il pezzo.
- Fora tutti i cerchi: trova i cerchi del disegno (o quelli scelti) e li fora; con un modello 3D fora i suoi fori.
- Smussa tutti i bordi: passa la fresa a punta su tutti i bordi chiusi.
- Sgrossa e finisci: su un modello 3D aggiunge la sgrossatura e la finitura.
- Salva come macro: ricorda le lavorazioni della lista, con le loro regolazioni, per rifarle su un altro disegno.
- Guida a pulsanti accesi: in alto nella colonna di destra una striscia dice a che passo sei (da 1 a 6) e che cosa fare; il pulsante da premere è acceso in verde, anche nella barra laterale e dentro gli strumenti. All'inizio chiede da che cosa parti: un file, una forma o un testo. Si spegne con una spunta.
- Assistente AI nel CAM: nelle impostazioni c'è «Configurazione AI», dove metti la tua chiave. Nel CAM una casella dove scrivi o detti col microfono quello che vuoi fare; l'assistente prepara le lavorazioni e tu le controlli. Non manda mai niente alla macchina.

## Versione 0.4.40 · 24/12/2026

- Libero 4 assi: nuovo modo di lavoro con sedici lavorazioni (tasca, contorno, foratura, filetto, smusso, incisione a V, laser vettore e immagine, rilievo 3D, tasca, contorno, foratura, smusso e filetto 3D, rilievo rotativo) sullo stesso pezzo montato sul quarto asse.
- Quattro facce del pezzo: Sopra (0°), Sotto (180°), Davanti (270°) e Dietro (90°). Ogni lavorazione ha la sua faccia; il mandrino la porta in alto da solo e la fresa sale prima di ogni giro.
- Disegni e percorsi si vedono e si scelgono solo sulla loro faccia, con un disegno che mostra quale faccia è in alto.
- Rilievo 3D e lavorazioni 3D sulle facce: il calcolo vede il modello girato sulla faccia scelta.
- Laser sulle facce: il laser va a fuoco sulla superficie della faccia e poi il pezzo gira.
- Faccia ad angolo libero: quinto pulsante «Angolo», con il campo dei gradi, per lavorare a qualsiasi angolo da 0 a 360°.
- Ripeti a giro: la stessa lavorazione rifatta attorno al pezzo, da 2 copie in su; passo in gradi a scelta, oppure giro intero diviso per il numero di copie.
- Avvolgi sul tondo: il disegno piano si avvolge attorno al pezzo, che gira mentre la fresa lavora; diametro di avvolgimento a scelta o quello del grezzo.
- Scanalature attorno al pezzo: un pulsante crea la linea lungo l'asse e la lavorazione ripetuta a giro, poi apre le regolazioni.
- Nel Libero 4 assi il Rilievo rotativo offre anche «Prepara il grezzo a diametro» e sgrossatura più finitura con due frese diverse.
- Rilievo rotativo: il modello ora gira nello stesso verso del mandrino. Un pezzo non simmetrico (una statuina, una scritta in rilievo) prima usciva specchiato; ora esce diritto.
- Libero 3 assi: nell'elenco c'è anche «Rilievo 4 assi», che con una conferma porta il progetto a Libero 4 assi e apre grezzo e origine.
- Rilievo 3D nel modo libero: stesse voci e stesso calcolo del Rilievo 3D guidato.
- Lista dei percorsi, modelli di lavorazione: le regolazioni di un percorso si salvano con un nome e si riusano in altri progetti.
- Lista dei percorsi, gruppi: più percorsi sotto lo stesso nome, da accendere e spegnere insieme.
- Lista dei percorsi, un file NC per ogni fresa: l'esportazione divide il lavoro in un file per fresa.
- Lista dei percorsi, riordino per fresa: mette vicini i percorsi con la stessa fresa per fare meno cambi, mostrando il nuovo ordine prima di applicarlo.
- Lista dei percorsi, scheda del lavoro: foglio con grezzo, origine, percorsi nell'ordine di lavoro, frese e cambi fresa.
- Lista dei percorsi, unione: i percorsi uguali diventano uno solo con tutti i loro oggetti.
- Lista dei percorsi, schiera: gli oggetti del percorso ripetuti a righe e colonne, fino a 400 pezzi.
- Lista dei percorsi, protezione: un percorso protetto non si può modificare né eliminare per sbaglio.
- Tutte le voci nuove hanno il loro disegno nella finestra e sono tradotte in italiano, inglese, tedesco, spagnolo e francese.

## Versione 0.4.39 · 23/12/2026

- Due stili nuovi nelle Impostazioni del programma (pulsante con l'ingranaggio, in alto): ora gli stili sono sei.
- Stile Artico: grigio-blu freddo e riposante, con testi chiari e selezioni azzurre.
- Stile Mocha: blu-viola scuro e morbido, con testi color lavanda chiaro e selezioni viola.
- I due stili nuovi valgono per tutto il programma, compresa la pagina CAM, e restano scelti anche dopo la chiusura.
- I nomi dei due stili sono tradotti in italiano, inglese, tedesco, spagnolo e francese.
- I quattro stili di prima (Petrolio, Chiaro, Scuro, Schiarito) restano identici.

## Versione 0.4.38 · 23/12/2026

- Se il pulsante Aggiorna non fa partire lo scaricamento hai una versione fino alla 0.4.33: scarica ADL_Z1_CAM-setup.exe da questa pagina e installalo sopra, una volta sola; da lì in poi gli aggiornamenti partono dal pulsante.
- Questa versione contiene tutte le novità della 0.4.37, elencate qui sotto.
- Smusso 3D rifatto da capo: si scelgono le facce piane del modello e la fresa smussa il bordo esterno o i bordi dei fori, con le stesse voci di Makera Studio; i piani si lavorano dal più alto al più basso.
- Smusso 3D, cosa in più: le strategie dello Smusso 2D anche sul bordo della faccia (larghezza, attacco ad arco, sovrapposizione, rallentamento negli spigoli, punto d'ingresso, passate di fianco, sovrametallo, ordine, fresa a sfera, punte e strettoie).
- Smusso 3D, cosa in più: trova da solo gli spigoli, su tutte le facce piane rivolte in alto, bordi esterni e bordi di tasche e fori.
- Smusso 3D, cosa in più: angolo minimo dello spigolo, per lasciare stare gli spigoli troppo aperti.
- Smusso 3D, cosa in più: fori tondi esclusi per diametro.
- Smusso 3D, cosa in più: facce da escludere, scelte sul modello.
- Smusso 3D, cosa in più: spigoli ripidi saltati sopra una pendenza scelta.
- Smusso 3D, cosa in più: riconosce gli spigoli già arrotondati.
- Smusso 3D, cosa in più: smusso già disegnato nel modello, con il fianco della fresa che combacia con la faccia.
- Smusso 3D, cosa in più: distanza di sicurezza dalle pareti vicine; il tratto troppo vicino non si lavora e il programma lo dice.
- Smusso 3D, cosa in più: raccordo tondo con fresa a sfera, a passate affiancate.
- Smusso 3D, cosa in più: spigoli non orizzontali, la fresa segue lo spigolo in altezza.
- Laser immagine rifatto da capo: scala di grigi, bianco e nero e retinatura, angolo di scansione, uno o due versi, passate, luminosità, contrasto e gamma, come in Makera Studio.
- Laser immagine, cosa in più: puntini per le foto con i metodi Stucki e Jarvis.
- Laser immagine, cosa in più: retino da giornale, con punti tondi più grossi dove l'immagine è scura.
- Laser immagine, cosa in più: mezzitoni con celle per pollice e angolo delle file a scelta.
- Laser immagine, cosa in più: schizzo, incide solo i bordi netti tra chiaro e scuro.
- Laser immagine, cosa in più: negativo, scambia chiaro e scuro.
- Laser immagine, cosa in più: correzione della larghezza del punto, per non allargare i tratti scuri.
- Laser immagine, cosa in più: angolo in più a ogni passata; con 90 gradi le passate si incrociano.
- Laser immagine, cosa in più: immagine già pronta, una riga per ogni riga di punti, senza ricalcolo.
- Laser immagine, cosa in più: potenza minima nella scala di grigi; il bianco resta spento.
- Laser immagine, cosa in più: parete inclinata in bianco e nero, con la potenza che sale vicino al disegno.
- Laser immagine, cosa in più: formula del grigio a scelta (media, pesata, ottica, pesi propri).
- Laser immagine, cosa in più: ridimensionamento morbido dell'immagine.
- Laser immagine, cosa in più: regolazioni salvate con un nome, da richiamare.
- Laser immagine, cosa in più: prova dell'intervallo, quadratini con righe sempre più fitte per trovare la distanza giusta.
- PCB rifatto da capo: nella finestra «Genera sequenza PCB» la nuova «Strategia della faccia» crea in un colpo i percorsi nell'ordine di Makera Studio: rame, serigrafia, maschera, fori e bordo. Ogni processo si accende e si spegne e ha il suo disegno.
- PCB, rame: tolto tutto con una fresa e, se si vuole, rifinito con una seconda più stretta; il programma propone le frese adatte alle schede.
- PCB, serigrafia: incisa col laser sulle linee del file, con potenza, velocità, passate e riempimento.
- PCB, maschera: tolta dalle piazzole con l'utensile apposito.
- PCB, fori: un gruppo per ogni diametro; se la fresa è più piccola del foro lo allarga girando, se è uguale fora.
- PCB, bordo: taglio a tutto spessore con ponticelli che tengono la scheda.
- PCB: si leggono anche i file della maschera (.gts, .gbs) e della serigrafia (.gto, .gbo), sopra e sotto.
- PCB, cosa in più: isolamento a passate, la fresa gira solo intorno alle piste, da 1 a 10 volte, con la sovrapposizione scelta.
- PCB, cosa in più: isolamento con una linea sola (Voronoi), a metà strada tra un rame e l'altro; è il modo più veloce.
- PCB, cosa in più: rame tolto solo in una zona, dentro i disegni chiusi selezionati.
- PCB, cosa in più: una sola fresa per tutti i fori, senza cambi utensile.
- PCB, cosa in più: ponticelli del bordo scelti (quanti, larghezza, altezza e posizione lungo il bordo).
- PCB, cosa in più: margine del taglio dal bordo, per lasciare la scheda un po' più grande.
- PCB, cosa in più: pannello di più copie della stessa scheda, in colonne e righe, in un solo lavoro.
- PCB, cosa in più: terza fresa per il rame, lavora solo dove la seconda non è entrata.
- PCB, cosa in più: toglie scritte e piste che non toccano nessuna piazzola.
- PCB, cosa in più: fori ricavati dalle piazzole quando manca il file dei fori.
- Tutte le cose in più partono spente: spente, il file NC è quello di prima. Ognuna ha il suo interruttore, il suo disegno e la spiegazione.
- Messaggi di errore chiari e tradotti per ogni valore sbagliato o richiesta impossibile delle nuove lavorazioni.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.4.37 · 23/12/2026

- Smusso 3D rifatto da capo: si scelgono le facce piane del modello e la fresa smussa il bordo esterno o i bordi dei fori, con le stesse voci di Makera Studio; i piani si lavorano dal più alto al più basso.
- Smusso 3D, cosa in più: le strategie dello Smusso 2D anche sul bordo della faccia (larghezza, attacco ad arco, sovrapposizione, rallentamento negli spigoli, punto d'ingresso, passate di fianco, sovrametallo, ordine, fresa a sfera, punte e strettoie).
- Smusso 3D, cosa in più: trova da solo gli spigoli, su tutte le facce piane rivolte in alto, bordi esterni e bordi di tasche e fori.
- Smusso 3D, cosa in più: angolo minimo dello spigolo, per lasciare stare gli spigoli troppo aperti.
- Smusso 3D, cosa in più: fori tondi esclusi per diametro.
- Smusso 3D, cosa in più: facce da escludere, scelte sul modello.
- Smusso 3D, cosa in più: spigoli ripidi saltati sopra una pendenza scelta.
- Smusso 3D, cosa in più: riconosce gli spigoli già arrotondati.
- Smusso 3D, cosa in più: smusso già disegnato nel modello, con il fianco della fresa che combacia con la faccia.
- Smusso 3D, cosa in più: distanza di sicurezza dalle pareti vicine; il tratto troppo vicino non si lavora e il programma lo dice.
- Smusso 3D, cosa in più: raccordo tondo con fresa a sfera, a passate affiancate.
- Smusso 3D, cosa in più: spigoli non orizzontali, la fresa segue lo spigolo in altezza.
- Laser immagine rifatto da capo: scala di grigi, bianco e nero e retinatura, angolo di scansione, uno o due versi, passate, luminosità, contrasto e gamma, come in Makera Studio.
- Laser immagine, cosa in più: puntini per le foto con i metodi Stucki e Jarvis.
- Laser immagine, cosa in più: retino da giornale, con punti tondi più grossi dove l'immagine è scura.
- Laser immagine, cosa in più: mezzitoni con celle per pollice e angolo delle file a scelta.
- Laser immagine, cosa in più: schizzo, incide solo i bordi netti tra chiaro e scuro.
- Laser immagine, cosa in più: negativo, scambia chiaro e scuro.
- Laser immagine, cosa in più: correzione della larghezza del punto, per non allargare i tratti scuri.
- Laser immagine, cosa in più: angolo in più a ogni passata; con 90 gradi le passate si incrociano.
- Laser immagine, cosa in più: immagine già pronta, una riga per ogni riga di punti, senza ricalcolo.
- Laser immagine, cosa in più: potenza minima nella scala di grigi; il bianco resta spento.
- Laser immagine, cosa in più: parete inclinata in bianco e nero, con la potenza che sale vicino al disegno.
- Laser immagine, cosa in più: formula del grigio a scelta (media, pesata, ottica, pesi propri).
- Laser immagine, cosa in più: ridimensionamento morbido dell'immagine.
- Laser immagine, cosa in più: regolazioni salvate con un nome, da richiamare.
- Laser immagine, cosa in più: prova dell'intervallo, quadratini con righe sempre più fitte per trovare la distanza giusta.
- PCB rifatto da capo: nella finestra «Genera sequenza PCB» la nuova «Strategia della faccia» crea in un colpo i percorsi nell'ordine di Makera Studio: rame, serigrafia, maschera, fori e bordo. Ogni processo si accende e si spegne e ha il suo disegno.
- PCB, rame: tolto tutto con una fresa e, se si vuole, rifinito con una seconda più stretta; il programma propone le frese adatte alle schede.
- PCB, serigrafia: incisa col laser sulle linee del file, con potenza, velocità, passate e riempimento.
- PCB, maschera: tolta dalle piazzole con l'utensile apposito.
- PCB, fori: un gruppo per ogni diametro; se la fresa è più piccola del foro lo allarga girando, se è uguale fora.
- PCB, bordo: taglio a tutto spessore con ponticelli che tengono la scheda.
- PCB: si leggono anche i file della maschera (.gts, .gbs) e della serigrafia (.gto, .gbo), sopra e sotto.
- PCB, cosa in più: isolamento a passate, la fresa gira solo intorno alle piste, da 1 a 10 volte, con la sovrapposizione scelta.
- PCB, cosa in più: isolamento con una linea sola (Voronoi), a metà strada tra un rame e l'altro; è il modo più veloce.
- PCB, cosa in più: rame tolto solo in una zona, dentro i disegni chiusi selezionati.
- PCB, cosa in più: una sola fresa per tutti i fori, senza cambi utensile.
- PCB, cosa in più: ponticelli del bordo scelti (quanti, larghezza, altezza e posizione lungo il bordo).
- PCB, cosa in più: margine del taglio dal bordo, per lasciare la scheda un po' più grande.
- PCB, cosa in più: pannello di più copie della stessa scheda, in colonne e righe, in un solo lavoro.
- PCB, cosa in più: terza fresa per il rame, lavora solo dove la seconda non è entrata.
- PCB, cosa in più: toglie scritte e piste che non toccano nessuna piazzola.
- PCB, cosa in più: fori ricavati dalle piazzole quando manca il file dei fori.
- Tutte le cose in più partono spente: spente, il file NC è quello di prima. Ognuna ha il suo interruttore, il suo disegno e la spiegazione.
- Messaggi di errore chiari e tradotti per ogni valore sbagliato o richiesta impossibile delle nuove lavorazioni.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.4.36 · 22/12/2026

- Libreria frese: ogni fresa del catalogo porta il nome commerciale scritto sulla confezione, con il gambo (1/8″, 4 mm, 6 mm), così si riconosce a colpo d'occhio.
- Libreria frese, numero personale: a ogni fresa si può dare un proprio numero o sigla per ritrovarla nel proprio parco utensili. È solo un riferimento personale: non cambia il numero T scritto nel file NC.
- Libreria frese, colonna «Numero personale» nell'elenco e campo nella scheda della fresa e nella finestra di creazione o modifica.
- Libreria frese, modello 3D: dalla scheda della fresa si apre il modello 3D vero dell'utensile del catalogo, da ruotare e guardare. Mentre arriva compare «Caricamento del modello 3D…»; se manca, il programma lo dice.
- Regolazioni delle lavorazioni in tre schede: «Regolazioni» con le voci di base, «Cose in più» con le aggiunte facoltative, «Confini e protezioni» con limiti e zone da non toccare. I comandi sono gli stessi di prima, solo ordinati.
- Scheda «Cose in più»: se la lavorazione non ha aggiunte, la scheda lo scrive invece di restare vuota.
- Scelta dei contorni dal disegno: il pulsante «Scegli contorni» apre una finestra con il disegno e l'elenco dei contorni chiusi. Passando su una voce il contorno si evidenzia; si spuntano quelli da usare e si conferma. Annullando resta tutto com'era.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.4.35 · 22/12/2026

- Guida (README) riscritta con tutte le novità: le lavorazioni rifatte da capo e, lavorazione per lavorazione, le cose in più rispetto a Makera Studio.
- Registro delle versioni (CHANGELOG.md) con tutte le versioni, dalla più recente alla prima.
- Immagini del programma rifatte con la versione attuale.
- Nessuna modifica al calcolo dei percorsi rispetto alla 0.4.34.

## Versione 0.4.34 · 21/12/2026

- Laser vettore con quattordici opzioni facoltative e campioni per regolare potenza, velocità, distanza e fuoco.
- Rilievo rotativo, Foratura 3D e Filetto 3D con nuove opzioni di lavorazione.
- Corretto il taglio fuori dalla tasca in alcune combinazioni della Tasca 2D.
- Scelta delle frese possedute e finiture del Rilievo 3D più chiare; migliorate le finestre di fotoincisione, forme e rilievi.
- Guide in cinque lingue e avanzamento visibile durante il download degli aggiornamenti.

## Versione 0.4.33 · 20/12/2026

- Dieci lavorazioni rifatte da capo: Contorno, Tasca, Foratura, Filetto e Smusso 2D, Incisione con fresa a V, Sgrossatura, Finitura e Contorno 3D, Rilievo 3D.
- Molte strategie nuove per ogni lavorazione, spente in partenza, con interruttore, spiegazione e pulsanti per accendere le consigliate o spegnerle tutte; i disegni mostrano dove passa la fresa.
- Rilievo 3D: 29 strategie, tra cui spirale, cerchi, raggi, quota costante, zone ripide e piane separate, scritte sul rilievo, segni di scalpello e altezza delle righine.
- Finitura 3D: 21 strategie; Contorno 3D: 19; Sgrossatura 3D: 10; Incisione a V: 21.
- All'inizio del percorso la fresa sale sempre prima di spostarsi.
- Percorsi a 4 assi calcolati molto più in fretta.
- Sgrossatura 3D su facce scelte: il fondo può essere scavato più in profondità della faccia.
- Guida e testi aggiornati nelle cinque lingue.

## Versione 0.4.32 · 17/12/2026

- Libreria utensili: nuove immagini per 31 frese del catalogo, nella scheda, nell'elenco e nella figura della fresa.
- Lunghezze totali corrette per le frese a spirale 3,175 x 42 (65 mm) e 3,175 x 25 (45 mm).
- Archi G18 e G19 letti nel piano giusto; cerchi disegnati con maggiore precisione.
- Filetto: un filetto disattivato non blocca più le altre frese.
- Anteprime dei materiali e dei grezzi corrette secondo materiale e forma scelti.
- Controllo dei sovrametalli corretto; leggibilità e allineamenti dell'interfaccia migliorati.

## Versione 0.4.31 · 15/12/2026

- Corretta l'identificazione delle frese piane nei progetti Makera: i parametri inattivi di filettatura non generano più utensili duplicati e cambi superflui nel CoinVise.

## Versione 0.4.30 · 15/12/2026

- Simulazione più fluida e pareti lavorate più regolari, con fresa 3D completa: tagliente colorato, gambo, attacco nero e rotazione visibile.
- Corretta l'interpretazione dei movimenti del quarto asse e dei riferimenti rotativi Z1/Z1 Pro. La simulazione parte dalla prima posizione XYZ completa dichiarata nel file e segnala durata nominale e anteprime parziali.
- Velocizzati i calcoli geometrici delle lavorazioni 3D e dei percorsi elicoidali; corretta la validazione delle tasche con utensili sagomati.
- Rafforzata la pulizia PCB: gestione delle adiacenze lineari e degli scostamenti dei contorni, con rifiuto del programma NC incompleto quando il calcolo geometrico fallisce.

## Versione 0.4.29 · 13/12/2026

- Corretta l’importazione dei progetti Makera: i simboli dei ponticelli non generano più tagli aggiuntivi. Migliorata la simulazione con avanzamento coerente con la velocità scelta, geometria 3D della fresa, maggiore risoluzione dei bordi e selettore della velocità più leggibile.

## Versione 0.4.28 · 13/12/2026

- Ottimizza il controllo continuo dei sovrametalli 3D escludendo geometricamente le facce irraggiungibili dalla fresa, conservando precisione e margini originali.

## Versione 0.4.27 · 13/12/2026

- Importazione Makera Studio corretta: quote e facce STEP, fondi automatici, sola finitura, supporti manuali, riferimenti dei modelli, smussi 3D e rilievi del quarto asse.

## Versione 0.4.26 · 13/12/2026

- Componente condiviso dei temi aggiornato per evitare il selettore del tema duplicato nelle viste incorporate. Selezione del tema conservata nel programma autonomo.

## Versione 0.4.25 · 13/12/2026

- Libreria utensili riorganizzata con raccolte dedicate, elenco compatto, anteprima 3D integrata e scheda tecnica. Azioni contestuali, layout adattivo e cinque lingue, con dati e parametri per materiale conservati.

## Versione 0.4.24 · 13/12/2026

- Libreria utensili: raccolta Le mie frese distinta dal catalogo completo, nomi tecnici leggibili e trasferimento JSON con riferimenti di possesso.
- Modelli 3D parametrici delle famiglie con rotazione, ingrandimento e descrizioni in cinque lingue; geometrie incomplete e quote da chiarire segnalate.
- Geometria nominale della fresa da smusso a 90 gradi collegata a scheda, progetto, NC e simulazione, con sporgenza montata distinta dalla lunghezza totale.
- Anteprime degli utensili e illustrazioni delle strategie concorde e discorde migliorate, conservando i parametri di taglio personali.

## Versione 0.4.23 · 13/12/2026

- Dati macchina mancanti distinti dalle capacita nulle, con conservazione dei parametri manuali.
- Completati gli sfondi del tema Schiarito.
- Disegni quotati degli utensili coerenti con i dati dimensionali disponibili, preservando la simulazione CAM.
- Note di versione separate dall'esito della ricerca aggiornamenti.

## Versione 0.4.22 · 12/12/2026

- Correzioni CAM e miglioramenti dell’interfaccia.
- Profilo Makera Z1 Pro con limiti dichiarati e fonte; conservati i limiti manuali piu restrittivi.
- Calcolo percorsi con grezzo rettangolare senza richiesta di diametro cilindrico.
- Dimensioni dell’immagine regolabili direttamente nella creazione del rilievo.
- Finestra Tecnologia piu ampia, selezione Sagoma leggibile e quattro stili persistenti: Petrolio, Chiaro, Scuro e Schiarito.
- Aggiornati i componenti condivisi delle lavorazioni sagomate e degli ingressi a rampa.
- Ricerca aggiornamenti con stato ed esito distinti dalle novita della versione.

## Versione 0.4.21 · 10/12/2026

- Allarga il pannello Crea e mantiene leggibile Parallelepipedo. Segnala gli ingombri disponibili per il quarto asse Z1/Z1 Pro. Conserva i disegni originali delle frese nella simulazione e corregge la partenza dei percorsi con risalita prima dello spostamento XY.

## Versione 0.4.20 · 10/12/2026

- Rende accessibili Annulla, Ripeti, Elimina e Cancella tutto nella barra esistente. Mostra la fresa 3D con le eliche del modello incluso, adattata alle misure e al profilo dell'utensile.

## Versione 0.4.19 · 10/12/2026

- Migliora le finestre e gli aiuti CAM, inclusa la sgrossatura 3D; chiarisce cicli, incastri, intarsi, PCB e flussi NC. Ripristina le anteprime originali delle frese e corregge il blocco dell'aggiornamento con CAM vuoto.

## Versione 0.4.18 · 10/12/2026

- Corregge la continuità dell’anteprima 3D e amplia i Piani orizzontali Barile/Profilo, con regioni e proposte da residuo. Conserva i dati originali dei progetti Makera.

## Versione 0.4.17 · 10/12/2026

- Estende i limiti riferiti al contatto con sovrametallo laterale sferico alle finiture tra due guide e a cresta costante, conservando facce selezionate e fori nelle configurazioni supportate.
- Estende la sbavatura alle rampe piane con bordi rettilinei obliqui o orizzontali, conservando i riferimenti precedenti, la geometria fisica della fresa a V e la protezione degli angoli.
- Combina Quota costante e Righe nelle zone Ripido/Piano con utensili sagomati reali, conservando più profondità e ripresa dal residuo.
- Le cavità 2.5D dal rilievo supportano scale positive sugli assi ortogonali, con margini, quota del piano e fondo espressi in millimetri del progetto; mostra l’ingombro rispetto al grezzo senza modificarlo automaticamente. Le cavità salvate si riaprono conservando i campioni e i parametri della ricetta, con anteprima e nuova copia alla conferma.
- Aggiunge il confronto dei parametri di taglio da snapshot per Quota costante e Ripido/Piano sagomati a più profondità, distinguendo il passo Z o Z/XY dall’impegno laterale e conservando l’applicazione esplicita.
- L’importazione Makera conserva i dati originali e le associazioni delle lavorazioni multiutensile; le mantiene disattivate con un avviso nominativo finché le fasi dei diversi utensili non sono ricostruite.

## Versione 0.4.16 · 10/12/2026

- Tasca 3D con sagome Barile e Profilo reali: strategie a giri, parallela e adattiva, riprese dal residuo, finitura, livelli intermedi e ingressi lineari, elicoidali o automatici nelle opzioni supportate.
- Finiture XYZ con sagome reali ampliate, inclusa Quota costante con passate a più profondità e ripresa dal residuo; proposte tecnologiche collegate al materiale e allo stock.
- Sovrametallo laterale con limiti riferiti al contatto sferico nelle finiture a righe, Quota costante, Ripido/Piano, Pencil, radiale, circolare, spirale e incrociata a profondità singola, conservando facce selezionate e fori nel programma NC.
- Nuovi strumenti per prismi, sbavatura dei bordi e raccordi lavorati; cavità 2.5D dal rilievo con fonte e ricetta conservate.
- Editor dei percorsi ampliato per laser XYZ, lavorazioni a più utensili, sequenze miste e tratti rotativi XYZ+A, con gestione delle porzioni, degli avanzamenti e della cronologia del progetto.
- Analisi geometrica dell'accesso XYZ per pose, punti campionati e celle dimostrate della superficie, con sagoma e portautensile dichiarati, ostacoli espliciti e casi indeterminati distinti.
- Mappe di altezza e pendenza, sezioni XY/XZ/YZ e misure aggiuntive sui modelli trasformati.
- Importazione Makera migliorata e conservazione dei gruppi e delle lavorazioni riconosciute; le lavorazioni prive dei dati necessari restano disattivate.
- Finestra Tasca 2D più compatta, miniature delle strategie e guide contestuali aggiornate nelle cinque lingue.

## Versione 0.4.15 · 08/12/2026

- Aggiunto il pannello Cicli automatici con selezione delle geometrie, gruppi, esclusioni, ricette trascinabili e anteprima NC separata, nelle cinque lingue.
- Completate le proposte dei parametri per punte e frese per filettare, usando le quote reali dei fori 3D selezionati.
- Ampliata la lettura delle scene MKC e collegata la foratura 3D alle facce selezionate nel progetto originale.

## Versione 0.4.14 · 08/12/2026

- Compatta la barra strumenti CAM con menu temporanei a una colonna e conserva i controlli dello strumento attivo. Migliora apertura dei progetti Makera Studio e MKC storici, estende i limiti al contatto per Pencil e cresta costante e aggiorna la compatibilita dei dati utensili e delle ricette. Include la grafica prodotto aggiornata.
- Estende i limiti al contatto a Pencil e cresta costante, riconosce i contenitori MKC storici e conserva identita e regolazioni dei cicli automatici. Aggiorna il nucleo dei parametri utensile e le indicazioni nelle cinque lingue.
- Compatta la barra strumenti CAM a 86 pixel e sostituisce il pannello laterale permanente con un menu temporaneo a una colonna, mantenendo attivi i controlli dello strumento scelto e la collocazione originale dei comandi file.
- Riconosce i modelli STL diretti nei progetti Makera Studio, conserva un campione MKS salvato dalla versione 0.1.4.0 Beta e abilita il limite al contatto nelle finiture a quota costante e ripido/piano con controllo delle quote NC.

## Versione 0.4.13 · 08/12/2026

- Riorganizza tutti gli strumenti CAM in sei categorie con pannello affiancato richiudibile; mantiene Annulla, Ripeti ed Elimina direttamente accessibili. Chiarisce macchina fisica, profilo NC, limiti dei controller e formati nella finestra di impostazione del lavoro; distingue dimensioni personalizzate, grezzi preimpostati e campi del quarto asse. Aggiorna etichette e suggerimenti nelle cinque lingue.
- Mantiene Annulla, Ripeti ed Elimina sempre accessibili e distingue i campi del grezzo per barra quadra e tonda.
- Riorganizza la barra CAM in categorie con pannello affiancato e chiarisce macchina, profilo NC, dimensioni del grezzo e formati nella finestra di impostazione del lavoro.

## Versione 0.4.12 · 08/12/2026

- Integra controllo aggiornamenti automatico ogni 30 minuti, pulsante Aggiorna persistente con novità, download interno, installazione e riavvio; estende i limiti al contatto oltre il bordo dei modelli nelle finiture CAM supportate.

## Versione 0.4.11 · 08/12/2026

- Rende visibile il controllo aggiornamenti nei tre programmi, con nuova versione e accesso al download; completa le riprese 3D con limite al contatto nei CAM.

## Versione 0.4.10 · 08/12/2026

- Aggiorna i tre prodotti e integra preparazione immagini AI locale, dati utensili e passate 3D nei programmi CAM.
- Aggiunge il riferimento al contatto sferico nelle finiture XYZ
- Controlla i sovrametalli sul programma NC finale
- Corregge sovrametalli XY e Z sulle sagome e finiture 3D
- Aggiunge riconoscimento delle regioni e ordine delle lavorazioni 3D
- Aggiunge livelli intermedi ascendenti nella sgrossatura 3D
- Aggiunge finitura dedicata dei piani orizzontali
- Aggiunge rilevamento delle quote piane nella sgrossatura 3D
- Aggiunge finitura combinata 3D secondo la pendenza
- Aggiunge limiti liberi e superfici protette nelle lavorazioni 3D
- Aggiunge finiture 3D tra curve e superfici guida
- Aggiunge finitura elicoidale 3D continua con discesa regolabile
- Aggiunge finiture 3D radiali, concentriche, a spirale e incrociate
- Aggiunge sgrossatura adattiva 3D con ingressi elicoidali e riprese da residuo
- Aggiunge finitura a cresta costante sulle superfici 3D
- Aggiunge finitura Pencil XYZ per angoli e gole 3D
- Aggiunge forme 3D, incisione artistica e riprese dal residuo volumetrico
- Aggiunge disegno vettoriale, testi avanzati, composizione dei rilievi e intarsi V B T
- Amplia postprocessor, operazioni NC, immagini, incastri e rilievi da modelli
- Converte i percorsi calcolati correnti in disegni modificabili conservando origine, quote e provenienza
- Aggiunge importazione NC come vettori modificabili con anteprima, quote conservate ed esportazione SVG e DXF
- Normalizza le parole NC compatte e i commenti nelle macro con lettura rigorosa condivisa
- Aggiunge macro non geometriche prima e dopo le lavorazioni e conserva stati e tempi con mappa superficiale
- Allinea la licenza ADL CAM al prodotto del sito e conserva le chiavi precedenti
- Aggiunge profili NC modificabili e compatibilita scene Makera; corregge nome e sottotitolo ADL CAM
- Aggiunge importazione vettoriale PDF/EPS e conserva livelli colori unita e blocchi DXF
- Completa preparazione laser e fasi miste, esportazione SVG/DXF e allineamento versioni pubbliche
- Aggiunge bassorilievi da immagini e TIFF a 16 bit con anteprima e modelli incorporati
- Collega mappe superficiali PCB per faccia e impedisce la doppia compensazione nel controller
- Completa incastri essenziali e sequenza PCB fronte-retro con pulizia selettiva
- Aggiunge testi modificabili e amplia importazione PCB; titolo MillDeck Evoluzione CAM
- Aggiunge operazioni tra forme con anteprima e conservazione degli originali
- Aggiunge ritaglio rotazione e correzioni delle immagini con anteprima
- Aggiunge vettorizzazione delle immagini con anteprima e importazione TIFF
- Incorpora le immagini nei progetti CAM e adatta gli indirizzi condivisi
- Aggiunge espressioni numeriche e modifica parametrica delle forme 2D
- Corregge apertura e salvataggio dei progetti Makera MKS e MKC
- Allinea gli aggiornamenti di ADL CAM e la lettura dei progetti MKS

## Versione 0.4.9 · 07/12/2026

- Installer ADL CAM con icona aggiornata
- Completa importazione Makera e apertura dei file CAM

## Versione 0.4.7 · 07/12/2026

- Uniforma pulsanti e firma ADL nel piede pagina
- Aggiorna immagini frese, Informazioni e stabilità del piè di pagina
