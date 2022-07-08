# Cod Sheet Labels Part 🚧 
_Cod Sheet Labels Part_ permette di descrivere la consistenza del codice, le carte di guardia, la numerazione, la struttura fascicolare, i richiami e i sistemi di segnatura (fascicolare e a registro).  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codsheetlabelspart]].

Per aggiungere la parte, selezionare **_sheet labels_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Labels 
La sezione permette di descrivere e rappresentare su una tabella le carte del codice e i relativi sistemi di numerazione e segnatura, nonché la loro struttura fascicolare.

L'interfaccia presenta due operatori: _action_ e _adder_. Questi operatori permettono di creare e modificare una tabella. Nella tabella le righe rappresentano le carte reali del manoscritto; le colonne rappresentano i sistemi di etichettatura delle carte reali (numerazione e segnature) e la loro struttura fascicolare.

Nei due capitoli seguenti sono descritte le modalità di funzionamento degli operatori; nel terzo capitolo è illustrata la procedura da seguire per la compilazione della tabella e per la descrizione di numerazione, fascicolatura, richiami, segnature.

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

#### Rows
Inserendo un elemento di tipo _rows_ si aggiungono righe alla tabella. Il campo _count_ permette di indicare il numero di righe da aggiungere per ogni elemento

* _body_: permette di inserire le carte reali del manoscritto. Selezionando il _type_ _body_ e inserendo in _count_ il numero complessivo delle carte, ogni facciata delle carte inserite sarà rappresentata come una riga nella tabella. La tabella sarà dunque costituita da un numero di righe doppio rispetto al numero inserito in _count_.
* _front endleaf_ e _back endleaf_: permettono di inserire le carte di guardia rispettivamente anteriori e posteriori. Selezionando il _type_ _front endleaf_ o _back endleaf_, e inserendo in _count_ il numero complessivo delle carte di guardia anteriori o posteriori, ogni facciata delle carte inserite sarà rappresentata come una riga nella tabella. Le righe relative alle carte di guardia anteriori saranno inserite prima della prima carta del corpo del codice; le righe relative alle carte di guardia posteriori saranno inserite dopo l'ultima carta del corpo del codice. Ulteriori informazioni relative alle carte di guardia potranno essere inserite nella sezione [[Endleaves|Cod_SheetLabels_Part##Endleaves]] .

#### Columns
Inserendo un elemento di tipo _columns_ si aggiungono colonne alla tabella. Per ogni elemento si aggiunge una sola colonna alla volta, corrispondente al tipo prescelto:

* creando un elemento _quire_ nella tabella sarà aggiunta una colonna identificata dalla sigla _q_. È possibile creare un solo elemento del tipo _quire_. Il campo _name_ viene lasciato vuoto.
* creando un elemento _numbering_ nella tabella sarà aggiunta una colonna identificata dalla sigla _n_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _numbering_. Per la numerazione principale il campo _name_ è lasciato vuoto; tale numerazione sarà utilizzata come riferimento ogni volta che nello stesso _item_ è compilata una [[Cod Location|Cod_LocationRange_Brick]]. Per le numerazioni secondarie la compilazione del campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _catchword_ nella tabella sarà aggiunta una colonna identificata dalla sigla _c_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _catchword_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _signature_ nella tabella sarà aggiunta una colonna identificata dalla sigla _s_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _signature_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _register_ nella tabella sarà aggiunta una colonna identificata dalla sigla _r_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _register_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.


### Action
Permette, selezionando una colonna, sia di inserire/modificare le etichette attribuite ad essa nella tabella sia di fornire una descrizione dell'elemento rappresentato dalla colonna.

È costituito da tre operatori:

* _column_: permette di selezionare la colonna su cui si vuole intervenire; 
* _edit the selected column definition_: apre un editor che permette di fornire una descrizione dell'elemento prescelto. L'editor è utilizzabile per i soli elementi di tipo _numbering_, _catchword_, _signature_, _register_;
* _action_: è deputato all'inserimento di una formula che consente la compilazione rapida delle celle della colonna. L'editor è utilizzabile per i soli elementi di tipo _quire_, _numbering_, _signature_, _register_. Alternativamente, è possibile modificare direttamente il valore di una cella cliccando sul bottone _edit value_. Per ogni casella  è possibile anche aggiungere una nota cliccando sul bottone _edit note_.


### Procedura
Per la creazione e la compilazione della tabella è auspicabile seguire una procedura standardizzata, verificando ad ogni passaggio la correttezza delle informazioni inserite. 

#### Body, Front endleaf e Back endleaf
La prima operazione consiste nella creazione delle righe della tabella. Le righe della tabella corrispondono al doppio delle carte reali del codice (una riga per il recto e una per il verso di ciascuna carta), che includono le carte del corpo del testo (_body_) e le guardie (_front endleaf_ e _back endleaf_).
L'inserimento delle carte reali si effettua attraverso l' _adder_ nelle modalità descritte sopra.

#### Quire SONO QUI
Si consiglia di creare per prima la colonna relativa ai fascicoli: il calcolo dei fascicoli permette infatti di controllare la correttezza del conteggio delle carte del corpo del testo.

🚧 per ogni elemento.
A) La colonna relativa alla fascicolazione è creata attraverso l'aggiunta di un elemento _quire_ attraverso l' _adder_, secondo le modalità descritte sopra.

B) Dopo aver creato la colonna dedicata a _quire_ è possibile selezionarla nella casella _action_, utilizzando l'operatore _column_ e selezionando la sigla _q_ (o la sigla seguita da punto e dall'etichetta arbitraria attribuita con _name_ al momento dell'inserimento con _adder_).

C) Una volta selezionata la colonna è possibile compilarla attraverso l'inserimento di una formula nel campo _column_. Per i fascicoli la formula deve rispettare la seguente sintassi (inserisci punti 1-4 sopra, qui solo distinzioni tra applicazione quires e numberings):
A formula consists of these parts:
1 N=sheet number;
2 r/v=recto/verso (always r for quires);
3 *=sheet or %=page;
4 N=count of sheet/page labels to add;
5 value=value of the label(s) to add. Include in double quotes when it's a literal constant. Else, it can be an Arabic number, a Roman number, or a Latin/Greek letter, either uppercase or lowercase. In all these cases, the labels will be generated automatically: e.g. 1r*3=xi = assign labels xi, xii, and xiii to sheets 1r, 2r, and 3r. Quires have a special numbering, with form qN/M where N=sheet number and M=count of sheets in that quire. For instance, 1x2=q1/4 generates 16 labels like 1.1/4 for 1r and 1v, 1.2/4 for 2r and 2v, etc. where the initial number followed by dot is the quire ordinal number, while others correspond to N and M.

D) Alternativamente, è possibile modificare direttamente il valore di una cella cliccando sul bottone _edit value_. Per ogni casella  è possibile anche aggiungere una nota cliccando sul bottone _edit note_.

E) _edit the selected column definition_: apre un editor che permette di fornire una descrizione dell'elemento prescelto. L'editor è utilizzabile per i soli elementi di tipo _numbering_, _catchword_, _signature_, _register_;
I seguenti campi: (copia anche da vecchie linee guida).


#### Numbering
Si consiglia di creare prima la colonna relativa alla numerazione principale, e solo in seguito di aggiungere le colonne relative alle eventuali numerazioni secondarie.

#### Catchword

#### Signature

#### Register



## Endleaves
La sezione permette di elencare e descrivere le carte di guardia.


## Help
Offre una pagina di aiuto con le istruzioni per la compilazioni della sezione label.


## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
