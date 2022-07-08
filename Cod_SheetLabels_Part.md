# Cod Sheet Labels Part
_Cod Sheet Labels Part_ permette di descrivere la consistenza del codice, le carte di guardia, la numerazione, la struttura fascicolare, i richiami e i sistemi di segnatura (fascicolare e a registro).  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codsheetlabelspart]].

Per aggiungere la parte, selezionare **_sheet labels_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Labels 🚧 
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

Inserendo un elemento di tipo _rows_ si aggiungono righe alla tabella. Il campo _count_ permette di indicare il numero di righe da aggiungere per ogni elemento.

Inserendo un elemento di tipo _columns_ si aggiungono colonne alla tabella. Per ogni elemento si aggiunge una sola colonna alla volta, corrispondente al tipo prescelto:

* creando un elemento _quire_ nella tabella sarà aggiunta una colonna identificata dalla sigla _q_. È possibile creare un solo elemento del tipo _quire_. Il campo _name_ viene lasciato vuoto.
* creando un elemento _numbering_ nella tabella sarà aggiunta una colonna identificata dalla sigla _n_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _numbering_. Per la numerazione principale il campo _name_ è lasciato vuoto; tale numerazione sarà utilizzata come riferimento ogni volta che nello stesso _item_ è compilata una [[Cod Location|Cod_LocationRange_Brick]]. Per le numerazioni secondarie la compilazione del campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _catchword_ nella tabella sarà aggiunta una colonna identificata dalla sigla _c_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _catchword_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _signature_ nella tabella sarà aggiunta una colonna identificata dalla sigla _s_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _signature_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.
* creando un elemento _register_ nella tabella sarà aggiunta una colonna identificata dalla sigla _r_. È possibile, attraverso inserimenti successivi, creare più elementi del tipo _register_. Il campo _name_ permette di aggiungere un'etichetta convenzionale.



 

Le colonne aggiunte compariranno  Il campo _name_ permette di attribuire un etichetta.


⚠️ Per la creazione e la compilazione della tabella è auspicabile seguire una procedura standardizzata, verificando ad ogni passaggio la correttezza delle informazioni inserite. 

     La prima operazione consiste nella creazione delle righe della tabella. Le righe della tabella corrispondono alle carte reali del codice, che includono le carte del corpo del testo (_body_) e le guardie (_front endleaf_ e _back endleaf_).
     Successivamente è possibile procedere alla creazione delle colonne. 
     Si consiglia di creare per prima la colonna relativa ai fascicoli (_quire_): il calcolo dei fascicoli permette infatti di controllare la correttezza del conteggio delle carte del corpo del testo.
     In seguito si consiglia di creare la colonna relativa alla numerazione principale (_numbering_), e solo in seguito di aggiungere le colonne relative alle eventuali numerazioni secondarie, alle parole di richiamo (_catchword_), alle segnature fascicolari (_signature_) e alle segnature a registro (_register_).


#### Body
Permette di inserire le carte reali del manoscritto. 

Selezionando il _type_ _body_ e inserendo in _count_ il numero complessivo delle carte, ogni facciata delle carte inserite sarà rappresentata come una riga nella tabella. La tabella sarà dunque costituita da un numero di righe doppio rispetto al numero inserito in _count_.

#### Front endleaf e Back endleaf
Permettono di inserire le carte di guardia rispettivamente anteriori e posteriori.

Selezionando il _type_ _front endleaf_ o _back endleaf_, e inserendo in _count_ il numero complessivo delle carte di guardia anteriori o posteriori, ogni facciata delle carte inserite sarà rappresentata come una riga nella tabella. Le righe relative alle carte di guardia anteriori saranno inserite prima della prima carta del corpo del codice; le righe relative alle carte di guardia posteriori saranno inserite dopo l'ultima carta del corpo del codice.

Ulteriori informazioni relative alle carte di guardia potranno essere inserite nella sezione [[Endleaves|Cod_SheetLabels_Part##Endleaves]] . 

#### Quire


La parte Quires descrive la fascicolazione del manoscritto. Per aggiungere la parte selezionare ms quires dal menù a tendina e cliccare +add part. 
È possibile indicare il fascicolo prevalente spuntando la casella corrispondente (binione, ternione, etc.); nel caso in cui il numero di diverse tipologie fascicolari si equivalga, è possibile spuntare più caselle.
La formula della fascicolazione può essere inserita direttamente nell’apposito campo formula, secondo le convenzioni correnti: i numeri o gli intervalli di numeri alla base indicano i singoli fascicoli o intervalli di fascicoli della stessa consistenza (i singoli fascicoli o intervalli sono separati da spazio bianco; gli intervalli sono indicati da trattino “-”), i numeri in esponente indicano la consistenza dei singoli fascicoli o degli intervalli di fascicoli (i numeri in esponente sono introdotti da “^”), segni di addizione o sottrazione ai numeri in esponente indicano eventuali modificazione nella consistenza dei fascicoli dovute ad addizione o sottrazione di carte.
Es. la formula “110+1, 2-312, 4-108-2”è resa “1^10+1 2-3^12 4-10^8-2”
Una volta inserita la formula, è necessario cliccare + Apply formula to set quires, in modo da trasformare la formula in fascicoli. Alternativamente, è possibile inserire manualmente i fascicoli cliccando su + add a new quire, e trasformarli nella formula cliccando + Set formula form quires.
Ciascun fascicolo o intervallo di fascicoli è composto dai seguenti campi.
●	tag
●	start/end*: indica gli estremi dell’intervallo di fascicoli della stessa consistenza; se si tratta di fascicolo singolo, indicare lo stesso numero di fascicolo in entrambi i campi.
●	count*: indica la consistenza del fascicolo o dell’intervallo di fascicoli. 
●	delta: indicare l’eventuale presenza di carte cadute o aggiunte rispetto al fascicolo originario.
●	note: stringa di testo libera (max 500 caratteri?). Il contenuto non è modellizzato ed è rintracciabile soltanto attraverso la ricerca libera. Si raccolgono qui dati e informazioni che non è possibile inserire ricorrendo ai modelli, es. strutture fascicolari anomale. È 

Per salvare tutti i dati inseriti cliccare su Save.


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
