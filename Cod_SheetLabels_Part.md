# Cod Sheet Labels Part 🚧 
_Cod Sheet Labels Part_ permette di descrivere la consistenza del codice, le carte di guardia, la numerazione, la struttura fascicolare, i richiami e i sistemi di segnatura (fascicolare e a registro).  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codsheetlabelspart]].

Per aggiungere la parte, selezionare **_sheet labels_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Labels 
La sezione permette di descrivere e rappresentare su una tabella le carte del codice e i relativi sistemi di numerazione e segnatura, nonché la loro struttura fascicolare.

L'interfaccia presenta due operatori: _action_ e _adder_. Questi operatori permettono di creare e modificare una tabella. Nella tabella le righe rappresentano le carte reali del manoscritto; le colonne rappresentano i sistemi di etichettatura delle carte reali (numerazione e segnature) e la loro struttura fascicolare.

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


### Procedura
⚠️ Per la creazione e la compilazione della tabella è auspicabile seguire una procedura standardizzata, verificando ad ogni passaggio la correttezza delle informazioni inserite. 

     La prima operazione consiste nella creazione delle righe della tabella. Le righe della tabella corrispondono alle carte reali del codice, che includono le carte del corpo del testo (_body_) e le guardie (_front endleaf_ e _back endleaf_).
     Successivamente è possibile procedere alla creazione delle colonne. 
     Si consiglia di creare per prima la colonna relativa ai fascicoli (_quire_): il calcolo dei fascicoli permette infatti di controllare la correttezza del conteggio delle carte del corpo del testo.
     In seguito si consiglia di creare la colonna relativa alla numerazione principale (_numbering_), e solo in seguito di aggiungere le colonne relative alle eventuali numerazioni secondarie, alle parole di richiamo (_catchword_), alle segnature fascicolari (_signature_) e alle segnature a registro (_register_) 

#### Body

#### Front endleaf e Back endleaf

#### Quire

#### Numbering

#### Catchword

#### Signature

#### Register



💀 ☠️ 👿 

## Endleaves
La sezione permette di elencare e descrivere le carte di guardia.


## Help
Offre una pagina di aiuto con le istruzioni per la compilazioni della sezione label.


## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
