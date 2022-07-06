# Asserted Chronotopes Brick 

**_Asserted Chronotopes_** è il modello deputato all'inserimento dei dati relativi a date e luoghi, con relative fonti.
Questa parte permette di inserire tutti i dati relativi a date e luoghi, con relative fonti: di stesura, di invio, di ricezione, di modifiche redazionali. 
La parte è ripetibile per ogni tipologia di data e luogo da inserire e per ogni ipotesi, qualora ve ne siano più di una.
Per aggiungere un cronotopo cliccare su _+add chronotope_. 

## Place
Permette di inserire i dati relativi al luogo.

* tag: può ospitare un'etichetta, variabile a seconda dell'item.
* value: permette di indicare il luogo. 🚧 come gestire tassonomia luoghi?
* assertion: permette di indicare l'attendibilità e le fonti della data topica, secondo il modello [[Assertion|Assertion_Brick]].


Prevede i seguenti campi (quelli obbligatori sono segnalati da asterisco):
⋅	Tag: ‘stesura gamma’; ‘stesura beta’; ‘stesura alfa’; ‘invio’; ‘ricezione’
⋅	Place*: luogo di stesura, di modifica redazionale o di invio (vd. norme generali)
⋅	Datation*: la data può essere inserita attraverso l’editor visuale oppure come stringa di testo. È possibile inserire:
1. date complete di anno-mese-giorno; 
2. date con solo anno e mese
3. date con solo anno
4. date al secolo
5. intervalli da-a
6. date ante quem e post quem
È consigliabile usare sempre l’editor visuale per evitare errori nell’inserimento. Per aprire l’editor visuale cliccare sulla freccia blu a destra del campo. Attraverso i flag è possibile indicare se si stratta di una datazione approssimativa (flag about), dubbia (flag dubious), o di una datazione al secolo (flag century). I flag non solo esclusivi: è possibile sceglierne più di uno. Nell’editor visuale value* indica l’anno, month il mese, day il giorno. L’inserimento di value* è obbligatorio: se non è conosciuto, inserire 0 come valore. Se la data da inserire è un secolo, inserire in value il numero del secolo in cifre arabe e flaggare century. Per inserire un intervallo (A-B), cliccare sul pulsante A-B e compilare i campi relativi alla data A e alla data B. Per inserire un termine ante quem compilare la data B e inserire 0 come value in A. Per inserire un termine post quem compilare la data A e inserire 0 come value in B. Il campo hint è opzionale e permette di aggiungere una breve nota a giustificazione del valore inserito.
⋅	text date: data del testo nella forma attestata (dall’edizione critica o dal codice)
⋅	sources: le fonti relative alla data e al luogo inseriti e i luoghi testuali collegati. Per aggiungere una fonte cliccare su +add. La parte è ripetibile per ogni fonte.
⋅	Tag: scegliere tra ‘fonte letteraria’ (per le lettere di/a Petrarca); ‘fonte documentaria’ (fonti in senso diplomatistico e archivistico); ‘fonte bibliografica’ (o riferimento bibliografico, o critico, per i riferimenti bibliografici moderni, es. Billanovich), ‘fonte manoscritta’, ‘altra fonte’ (per tutto il resto), 
⋅	Author*
⋅	Work
⋅	Location 
⋅	note
