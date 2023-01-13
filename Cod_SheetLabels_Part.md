# Cod Sheet Labels Part
_Sheet Labels Part_ permette di descrivere la consistenza del codice, le carte di guardia, la numerazione, la struttura fascicolare, i richiami e i sistemi di segnatura (fascicolare e a registro).  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codsheetlabelspart]].

Per aggiungere la parte, selezionare **_sheet labels_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Labels 
La sezione permette di descrivere e rappresentare su una tabella le carte del codice e i relativi sistemi di numerazione e segnatura, nonché la struttura fascicolare.

L'interfaccia presenta due operatori: _action_ e _adder_. Questi operatori permettono di creare e modificare una tabella. Nella tabella le righe rappresentano le carte reali del manoscritto; le colonne rappresentano la fascicolazione e i sistemi di numerazione e segnatura.  

Nei capitoli 'Adder' e 'Action' sono descritte le modalità teoriche di funzionamento degli operatori; nel capitolo 'Procedura' sono illustrati i passaggi da seguire per la compilazione della tabella e per la descrizione di numerazione, fascicolazione, richiami, segnature.  
Le istruzioni fondamentali per la compilazione della parte sono quindi consultabili al capitolo **'Procedura' [link]**, al quale si può passare direttamente.  

### Adder
Permette di aggiungere righe e colonne alla tabella. 
Il campo _type_ permette di selezionare il tipo di elemento da aggiungere. Gli elementi si suddividono in:

* rows
   * front endleaf
   * body
   * back endleaf
* columns
   * quire
   * numbering
   * catchword
   * signature
   * register


### Action
Permette, selezionando una colonna, sia di inserire/modificare le etichette attribuite ad essa nella tabella sia di fornire una descrizione dell'elemento rappresentato dalla colonna.

È costituito da tre operatori:

* _column_: permette di selezionare la colonna su cui si vuole intervenire; 
* _edit the selected column definition_: apre un editor che permette di fornire una descrizione dell'elemento prescelto. L'editor è utilizzabile per i soli elementi di tipo _numbering_, _catchword_, _signature_, _register_;
* _action_: è deputato all'inserimento di una **formula** che consente la compilazione rapida delle celle della colonna. L'editor è utilizzabile per i soli elementi di tipo _quire_, _numbering_, _signature_, _register_. Alternativamente, è possibile modificare direttamente il valore di ogni cella cliccando sul bottone _edit value_. Per ogni cella è possibile anche aggiungere una nota cliccando sul bottone _edit note_.

Il funzionamento della **formula** è dettagliato nei capitoli dedicati alla compilazione di _numbering_ e _quires_.  
La sintassi della formula si articola in questo modo

!!!
     numero di carta x numero di etichette = valore dell'etichetta
     -con il numero di carta si indica la carta reale da cui si intende cominciare l'attribuzione delle etichette;
     -con il numero di etichette si indica quante volte deve essere ripetuto il sistema di etichettatura specificato come valore dell'etichetta;
     -con il valore dell'etichetta si indica quale tipo di etichettatura si desidera assegnare alle celle.
!!!

### Rows
Per aggiungere righe alla tabella, selezionare un elemento di tipo _rows_.  
Il campo _count_ permette di indicare il numero di righe da aggiungere per l'elemento selezionato.

* _body_: permette di inserire le carte che compongono il corpo del manoscritto.  
Nel campo _type_ selezionare _body_; nel campo _count_ inserire il numero complessivo delle carte del corpo del manoscritto; cliccare il comando _+ add_.  
In questo modo viene creato un numero di righe pari al numero delle facciate (recto o verso) delle carte del corpo del manoscritto.  
Ad ogni riga è attribuita automaticamente un'etichetta costituita da un numero arabo progressivo seguito dall'indicazione r/v: 1r, 1v, 2r, 2v, etc..

* _front endleaf_: permette di inserire le carte di guardia anteriori.  
Nel campo _type_ selezionare _front endleaf_; nel campo _count_ inserire il numero complessivo delle carte di guardia anteriori; cliccare il comando _+ add_.  
In questo modo viene creato un numero di righe pari al numero delle facciate (recto o verso) delle carte di guardia anteriori.  
Ad ogni riga è attribuita automaticamente un'etichetta costituita da un numero arabo progressivo seguito dall'indicazione r/v, tra parentesi tonde: (1r), (1v), (2r), (2v), etc.  
Ulteriori informazioni relative alle carte di guardia potranno essere inserite nella sezione [[Endleaves|Cod_SheetLabels_Part##Endleaves]] .

* _back endleaf_: permette di inserire le carte di guardia posteriori.  
Nel campo _type_ selezionare _back endleaf_; nel campo _count_ inserire il numero complessivo delle carte di guardia posteriori; cliccare il comando _+ add_.  
In questo modo viene creato un numero di righe pari al numero delle facciate (recto o verso) delle carte di guardia posteriori.  
Ad ogni riga è attribuita automaticamente un'etichetta costituita da un numero arabo progressivo preceduto da /, seguito dall'indicazione r/v, tra parentesi tonde: (/1r), (/1v), (/2r), (/2v), etc.  
Ulteriori informazioni relative alle carte di guardia potranno essere inserite nella sezione [[Endleaves|Cod_SheetLabels_Part##Endleaves]] .

### Columns
Per aggiungere colonne alla tabella, selezionare un elemento di tipo _columns_.  
Il campo _name_ permette di attribuire un'etichetta all'elemento selezionato.

* _quire_: permette di inserire una colonna relativa alla fascicolazione del manoscritto.  
Nel campo _type_ selezionare quire_; il campo _name_ non deve essere compilato; cliccare il comando _+ add_.  
In questo modo viene creata una colonna etichettata "q", in cui è possibile esprimere la struttura fascicolare del manoscritto
.  
Formula

Editor: 

Ad ogni riga è attribuita automaticamente un'etichetta costituita da un numero arabo progressivo seguito dall'indicazione r/v: 1r, 1v, 2r, 2v, etc..


Per ogni elemento si aggiunge una sola colonna alla volta, corrispondente al tipo prescelto:

* creando un elemento _quire_ nella tabella sarà aggiunta una colonna identificata dalla sigla _q_. È possibile creare un solo elemento del tipo _quire_. Il campo _name_ viene lasciato vuoto.


* creando un elemento _numbering_ nella tabella sarà aggiunta una colonna identificata dalla sigla _n_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _numbering_. Per la numerazione principale il campo _name_ è lasciato vuoto; tale numerazione sarà utilizzata come riferimento ogni volta che nello stesso _item_ saranno indicate le carte, compilando una [[Cod Location|Cod_LocationRange_Brick]]. Per le numerazioni secondarie la compilazione del campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _catchword_ nella tabella sarà aggiunta una colonna identificata dalla sigla _c_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _catchword_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _signature_ nella tabella sarà aggiunta una colonna identificata dalla sigla _s_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _signature_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _register_ nella tabella sarà aggiunta una colonna identificata dalla sigla _r_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _register_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.




### Procedura
Per la creazione e la compilazione della tabella è auspicabile seguire una procedura standardizzata, verificando ad ogni passaggio la correttezza delle informazioni inserite. 

#### Body, Front endleaf e Back endleaf
La prima operazione consiste nella creazione delle righe della tabella. Le righe della tabella corrispondono al doppio delle carte reali del codice (una riga per il recto e una per il verso di ciascuna carta), che includono le carte del corpo del testo (_body_) e le guardie (_front endleaf_ e _back endleaf_).
L'inserimento delle carte reali si effettua attraverso l' _adder_ nelle modalità descritte sopra.

#### Quire
Il secondo passaggio consiste nella creazione e nella compilazione della colonna relativa ai fascicoli: il calcolo dei fascicoli permette infatti di controllare la correttezza del conteggio delle carte del corpo del testo.

a) La colonna relativa alla fascicolazione è creata attraverso l'aggiunta di un elemento _quire_ attraverso l' _adder_, secondo le modalità descritte sopra. Non inserire nulla nel campo _name_ (la fascicolazione è una sola!).

b) Dopo aver creato la colonna dedicata a _quire_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _q_.

c) Una volta selezionata la colonna è possibile compilarla attraverso l'inserimento di una **formula** nel campo _column_. Per i fascicoli la formula deve rispettare la seguente sintassi:

     numero di carta x numero di etichette = valore dell'etichetta
     -numero di carta: la carta reale da cui si intende cominciare l'inserimento della fascicolazione;
     -numero di etichette: quante volte deve essere ripetuto il sistema di fascicolazione specificato come valore dell'etichetta;
     -valore dell'etichetta: il numero progressivo del fascicolo e la sua consistenza, preceduti da "q" e separati da "/";

     es. 1x1=q1/4 permette la creazione di un fascicolo di 4 carte a partire da c. 1:
     -"1": l'assegnazione del numero di fascicolo partirà dalla carta 1 (il valore _recto_ è impostato di default per la fascicolazione);
     -"x1": il tipo di fascicolazione indicato sarà assegnato ad un solo fascicolo;
     -"=q1/4": il fascicolo aggiunto è il fascicolo n.1, dalla consistenza di 4 carte
     -saranno assegnate etichette alla colonna _q_ per le prime quattro carte: 1r sarà etichettata "1.1/4":
          -"1." indica che siamo all'interno del fascicolo 1;
          -"1/" indica che 1r è la prima carta del fascicolo;
          -"4" indica che il fascicolo è di 4 carte.
     -c. 2r sarà etichettata "1.2/4", c. 3r "1.3/4", c. 4r "1.4/4"; il _verso_ delle carte riceve la stessa etichetta del _recto_.

     es. 5x2=q2/8 permette la creazione di due fascicoli di 8 carte a partire da c. 5
     -"5": l'assegnazione del numero di fascicolo partirà dalla carta 5;
     -"x2": il tipo di fascicolazione indicato sarà assegnato a due fascicoli;
     -"=q2/8": il primo fascicolo aggiunto è il fasc. 2, dalla consistenza di 8 carte; sarà aggiunto anche il fasc. 3, sempre di 8 carte.
     -saranno assegnate etichette alla colonna _q_ per un totale di 16 carte": c. 5r sarà etichettata "2.1/8", c. 6r "2.2/8",..., c. 12r "2.8/8", 
      a c. 13r inizia il terzo fascicolo, dunque"3.1/8"

È sempre possibile editare manualmente il valore di una cella cliccando sul bottone _edit value_ all'interno della cella. 

🚧 Per i fascicoli irregolari si segnalano seguendo le norme della sintassi sopra definite: vedi IMPRESCINDIBILI


#### Numbering
Dopo quella della fascicolazione si inserisce la colonna dedicata alla numerazione. È possibile creare più colonne per descrivere numerazioni concorrenti che si trovano sul manoscritto. Si consiglia di creare sempre per prima la colonna relativa alla numerazione principale (di riferimento), e solo in seguito di aggiungere le colonne relative alle eventuali numerazioni secondarie.
Dopo aver compilato la colonna della numerazione attraverso la formula o manualmente, è possibile descriverne gli aspetti materiali attraverso una sottoparte dedicata.

a) La colonna relativa alla numerazione è creata attraverso l'aggiunta di un elemento _numbering_ attraverso l' _adder_, secondo le modalità descritte sopra. Per la numerazione principale non inserire nulla nel campo _name_; per le numerazioni secondarie è possibile assegnare, attraverso questo campo, un nome arbitario, che sarà aggiunto come suffisso al nome della colonna (es. "n.secondaria").

b) Dopo aver creato la colonna dedicata a _numbering_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _n_ (o la sigla seguita da _name_).

c) Una volta selezionata la colonna è possibile compilarla attraverso l'inserimento di una formula nel campo _column_. Per la numerazione la formula deve rispettare la seguente sintassi:

     numero di carta x numero di etichette = valore dell'etichetta
     -numero di carta: la carta reale da cui si intende cominciare l'inserimento della numerazione;
     -numero di etichette: quante carte o pagine (l'operatore * permette di inserire cartulazione; % paginazione) devono essere inserite;
     -valore dell'etichetta: il valore di partenza delle etichette da inserire (arabo, romano o alfabetico).

     es. 1*10=1 permette l'inserimento di 10 carte a partire da c. 1:
     -"1": l'assegnazione del numero di carta partirà da c. 1;
     -"*10": a partire dalla c. 1 sono inserite le etichette per 10 carte (20 caselle: le etichette _recto_ e _verso_ hanno lo stesso valore);
     -"1": le etichette inserite partiranno da 1, saranno in cifre arabiche;
     -saranno assegnate etichette alla colonna _n_ per le prime 10 carte: 1r e 1v saranno etichettate "1", 2r e 2v "2", etc.

     es. 11v%4=xi permette l'inserimento di 4 carte a partire da c. 11:
     -"11": l'assegnazione del numero di carta partirà da c. 11v;
     -"%4": a partire da c. 11v sono inserite le etichette per 4 pagine;
     -"xi": le etichette inserite partiranno da "xi" e saranno in cifre romane;
     -saranno assegnate etichette alla colonna _n_: 11v sarà etichettata "xi", 12r "xii", 12v "xiii", 13r "xiv".

È sempre possibile editare manualmente il valore di una cella cliccando sul bottone _edit value_ all'interno della cella. Questo avviene sempre quando l'etichette usate dalla numerazione non coincidano con cifre standard dei sistemi di numerazione utilizzati (es. "12 bis").

d) Il bottone _edit the selected column definition_ dà accesso a un editor che permette di fornire una descrizione della numerazione in oggetto.
L'editor prevede i seguenti campi:
* _rank_: lasciare vuoto;
* _pagination_: spuntare nel caso in cui si abbia paginazione e non cartulazione.;
* _system_: scegliere dal menù a tendina un sistema di numerazione tra: _arabo_, _romano_, _arabo+romano_ (nel caso di valori espressi con uso di cifre arabiche e numeri romani: es. C20 per 120), _misto_ (nel caso di numerazione che adotta su alcune carte il sistema arabo e su altre quello romano); _altro_.;
* _techinque_: selezionare dal menù a tendina tra: _inchiostro_, _lapis_, _n. meccanico_, _altro_;
* _position_: indicare la posizione della numerazione sulla carta, scegliendo dal menù a tendina tra: _marg. sup. est._, _marg. sup. cen._, _marg. sup. int._, _marg. inf. est._, _marg. inf. cen._, _marg. inf. int._, _intercol. sup._, _intercol. inf._, _altro_;
* _colors_: selezionare dal menù a tendina tra: _bruno scuro_, _bruno chiaro_, _rosso_, _altro_;
* _date_: permette di esprimere la datazione, secondo il modello Asserted Date;
* _note_: si raccolgono qui dati e informazioni che non è possibile inserire altrove, con particolare riferimento a eventuali salti o errori nella numerazione.

⚠️ Dopo aver compilato la sottoparte, salvarla cliccando sul tasto di spunta blu.


#### Catchwords

a) La colonna relativa ai richiami è creata attraverso l'aggiunta di un elemento _catchword_ attraverso l' _adder_, secondo le modalità descritte sopra. È possibile assegnare, attraverso il campo _name_, un nome arbitario, che sarà aggiunto come suffisso al nome della colonna.

b) Dopo aver creato la colonna dedicata a _catchword_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _c_ (o la sigla seguita da _name_).

c) La localizzazione dei richiami sul codice potrà essere espressa compilando la tabella manualmente in corrispondenza delle carte dove sono presenti i richiami (attraverso il tasto _edit value_).

d) Il bottone _edit the selected column definition_, in _adder_, dà accesso a un editor che permette di fornire una descrizione della serie di richiami in oggetto.
L'editor prevede i seguenti campi:
* _rank_: lasciare vuoto;
* _position_: posizione dei richiami sulla carta; selezionare un’opzione dal menu a tendina tra: _marg. inf. est, _marg. inf. cen._, _marg. inf. int_, _altro_;
* _vertical_: spuntare se i richiami sono verticali (il sistema seleziona automaticamente l’opzione più comune, ovvero la disposizione orizzontale);
* _decoration_: descrizione di eventuali motivi decorativi relativi ai richiam;
* _note_: si raccolgono qui dati e informazioni che non è possibile inserire altrove, con particolare riferimento a eventuali irregolarità nell'uso dei richiami.

COSA NUOVA

⚠️ Dopo aver compilato la sottoparte, salvarla cliccando sul tasto di spunta blu.


#### Signature

a) La colonna relativa alle segnature fascicolari è creata attraverso l'aggiunta di un elemento _signature_ attraverso l' _adder_, secondo le modalità descritte sopra. È possibile assegnare, attraverso il campo _name_, un nome arbitario, che sarà aggiunto come suffisso al nome della colonna.

b) Dopo aver creato la colonna dedicata a _signature_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _s_ (o la sigla seguita da _name_).

c) La localizzazione della segnatura sul codice potrà essere espressa o attraverso la formula, secondo le stesse modalità adottate per _numbering_, oppure compilando la tabella manualmente in corrispondenza delle carte interessate (attraverso il tasto _edit value_).

d) Il bottone _edit the selected column definition_, in _adder_, dà accesso a un editor che permette di fornire una descrizione della segnatura fascicolare in oggetto.
L'editor prevede i seguenti campi:
* _rank_: lasciare vuoto;
* _system_: scegliere dal menù a tendina un sistema di numerazione tra: _arabo_, _romano_, _alfabetico_, _altro_;
* _position_: indicare la posizione della segnatura sulla carta, scegliendo dal menù a tendina tra: _marg. sup. est._, _marg. sup. cen._, _marg. sup. int._, _marg. inf. est._, _marg. inf. cen._, _marg. inf. int._, _altro_
* _note_: si raccolgono qui dati e informazioni che non è possibile inserire altrove, con particolare riferimento a eventuali irregolarità nella segnatura fascicolare.

⚠️ Dopo aver compilato la sottoparte, salvarla cliccando sul tasto di spunta blu.


#### Register
a) La colonna relativa alle segnature a registro è creata attraverso l'aggiunta di un elemento _register_ attraverso l' _adder_, secondo le modalità descritte sopra. È possibile assegnare, attraverso il campo _name_, un nome arbitario, che sarà aggiunto come suffisso al nome della colonna.

b) Dopo aver creato la colonna dedicata a _register_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _r_ (o la sigla seguita da _name_).

c) La localizzazione della segnatura sul codice potrà essere espressa o attraverso la formula, secondo le stesse modalità adottate per _numbering_, oppure compilando la tabella manualmente in corrispondenza delle carte interessate (attraverso il tasto _edit value_).

d) Il bottone _edit the selected column definition_, in _adder_, dà accesso a un editor che permette di fornire una descrizione della segnatura a registro in oggetto.
L'editor prevede i seguenti campi:
* _rank_: lasciare vuoto;
* _position_: indicare la posizione della segnatura sulla carta, scegliendo dal menù a tendina tra: _marg. sup. est._, _marg. sup. cen._, _marg. sup. int._, _marg. inf. est._, _marg. inf. cen._, _marg. inf. int._, _altro_
* _note_: si raccolgono qui dati e informazioni che non è possibile inserire altrove, con particolare riferimento a eventuali irregolarità nella segnatura a registro.

⚠️ Dopo aver compilato la sottoparte, salvarla cliccando sul tasto di spunta blu.



## Endleaves
La sezione permette di elencare e descrivere le carte di guardia. Per descrivere le carte di guardia aggiungere un elemento _endleaf_ mediante [[editor|Editor_Brick]].
Per ogni elemento _endleaf_ è possibile indicare:
* _location_: la posizione, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]]; sarà possibile selezionare le carte di guardia inserite in tabella nella sezione _label_;
* _material_: selezionare da thesaurus tra: "membr." e "cart."
* _tag_: etichetta utile ai fine della ricerca;
* _chronotope_: indicare data e luogo della carta secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]].

⚠️ Dopo aver compilato la sottoparte, salvarla cliccando sul tasto di spunta blu.


## Help
Offre una pagina di aiuto con le istruzioni per la compilazioni della sezione label.


## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
