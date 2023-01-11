# Cod Hands Part

**Hands Part** permette di descrivere le mani responsabili della trascrizione del codice.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codhandspart]].

Per aggiungere la parte, selezionare **_hands_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Hand

Per ogni mano individuabile nel codice è creato un elemento _hand_ mediante un [[editor|Editor_Brick]].  

⚠️ Per ogni elemento _hand_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Creando un elemento _hand_ si accede a una schermata introduttiva dove è possibile compilare i seguenti campi e sezioni:

* EID
* name
* descriptions
* instances
* subscriptions
* references

🚧 🚧 🚧 ### EID
Permette di attribuire un identificativo convenzionale alla mano, che può essere richiamato in altre sezioni descrittive (parts) dell' item. Per ogni mano utilizzare l'etichetta convenzionale "h" seguita senza spazi da un numero progressivo (es. "h1", "h2", etc.).  
La compilazione del campo è obbligatoria.

🚧 La scelta dell'identificativo deve tenere conto delle regole generali di composizione degli EID (questo è eid, quindi unico? o unico nella parte?); il name è arbitrario e human friendly. In ogni caso si usano nomi convenzionali "mano 1", "copista a", o nome di copista quando noto (in questo caso l'EID permetterà il collegamento con l'eventuale Item Person collegato).


🚧 🚧 🚧 ### Name
Permette di attribuire un nome alla mano. Compilare il campo ripetendo l'ID, a meno che non sia possibile indicare una denominazione convenzionalmente utilizzata negli studi (es. 🚧 )





🚧 🚧 🚧 
* _descriptions_: ospita la descrizione dettagliata dei singoli interventi scrittori;
* _instances_: indica l'estensione e le caratteristiche generali dei singoli interventi scrittori;
* _subscriptions_: permette di elencare e descrivere le eventuali sottoscrizioni della mano in oggetto;
* _references_: permette di registrare l'eventuale bibliografia relativa alla mano in oggetto.
🚧 🚧 🚧 

Ciascuna di queste sezioni permette la creazione di elementi replicabili (ad es. un elemento _subscriptions_ per ogni sottoscrizione della stessa mano). È consigliabile compilare per prima cosa la sezione _instance_. Con _instance_ si indica ogni distinto intervento scrittorio effettuato da una stesso mano: 🚧 

     Non è stabilito un criterio univoco per l'individuazione delle diverse _instances_.
     Una sezione di codice trascritta da un unico copista che non presenti sostanziali differenze di scrittura può essere espressa come un'unica _instance_.
     Se invece in una porzione di codice trascritta da una stessa mano sono individuabili differenze formali nella scrittura (ad es. mutamento di tipologia grafica), o sono ricostruibili fasi di copia distinte cronologicamente e logicamente (come l'apposizione, da parte del copista stesso, di elementi paratestuali come rubriche, postille, commenti), queste sono espresse come _instances_ differenti.
     In ogni caso, la creazione di _instances_ rimane a discrezione del compilatore, dipendendo, da un lato, dalla presenza di segni che permettono di distinguere i singoli atti scrittori, dall'altro dal grado di approfondimento con cui si vuole descrivere la mano.

Ad ogni _instance_ corrisponde almeno una _description_. Se nella sezione _instances_ si precisa la localizzazione sul codice dell'intervento scrittori e si presentano alcune informazioni di carattere generale (tipologia grafico, tipo di intervento scrittorio, colore dell'inchiostro, dati cronotopici dell'atto di copia), nella sezione _description_ è possibile fornire una descrizione più approfondita, fino al livello dei singoli segni. 

      Una _instance_ andrà collegata necessariamente a una _description_. 
      È possibile comunque riferirsi ad un'unica _description_ per più _instances_, quando queste non presentino evidenti divergenze formali (o quando la _description_ sia abbastanza generica da comprenderle tutte).

!!!
Se una stessa mano è responsabile di più interventi scrittori distinti, questi sono tutti espressi all'interno di uno stesso elemento _hand_ come _instances_ distinte.
     
### Instances
Permette di indicare la localizzazione sul manoscritto dei singoli interventi scrittori e di offrirne una descrizione generale. 

L'elemento è replicabile per ogni singolo intervento scrittorio. La compilazione è obbligatoria: ogni mano deve essere espressa da almeno una _instance_.

⚠️ Per ogni elemento _instance_ inserito è necessario salvare cliccando sul tasto di spunta blu.

#### Script
Permette di indicare la tipologia grafica dell'intervento scrittorio. Selezionare un valore tra:

* gotica
* semigotica
* minuscola cancelleresca
* mercantesca antica
* corsiva umanistica
* antiqua
* altro

La compilazione del campo è obbligatoria.

#### Rank
Permette di esprimere il grado di attendibilità con cui l'intervento scrittorio è riferibile alla mano in oggetto. Nei casi dubbi il rank sarà maggiore di 0. 🚧 Se incerto viene ripetuto per ogni mano?

La compilazione del campo è facoltativa. Se non è indicato nessun _rank_ questo sarà interpretato come "0", ovvero "massima affidabilità".

#### Location
Permette di indicare la localizzazione sul codice dell'intervento sul codice, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

#### Description key
Permette di attribuire una chiave alla _instance_ che permette il collegamento con una _description_. Per collegare una _instance_ a una _description_ è necessario compilare il campo _key_ della sezione _description_ con la stessa chiave attribuita alla _instance_.

#### Typologies
Permette di indicare la tipologia dell'intervento scrittorio. Selezionare uno o più valori tra:

* testo
* postille
* commento
* correzioni
* integrazione
* rubriche
* segni paragrafematici
* titoli correnti
* segni di attenzione
* indici
* altro

La compilazione del campo è 🚧 obbligatoria.

#### Colors
Permette di indicare il colore dell'inchiostro utilizzato per l'intervento scrittorio. Selezionare uno o più valori tra:

* bruno scuro
* bruno chiaro
* rosso
* blu
* altro

La compilazione del campo è 🚧 obbligatoria.

#### Chronotopes
Permette di indicare i dati cronologici relativi all'intervento scrittorio, secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 
Se la datazione è deriva da una sottoscrizione (registrata nella sezione _subscriptions_), nel _tag_ relativo a _place_ e/o a _date_ si indica "sottoscrizione".

La compilazione del campo è 🚧 obbligatoria (anche solo indicando una data al secolo).

### Images
Per inserire immagini di una o più carte del codice che trasmettono l'intervento scrittorio, cliccare su **add image**. Per la compilazione vedi [[Image|Cod_Image_Brick]].

### Descriptions
Ospita la descrizione dettagliata di uno o più interventi scrittori.

L'elemento è replicabile. La sua compilazione è !facoltativa!.

⚠️ Per ogni elemento _description_ inserito è necessario salvare cliccando sul tasto di spunta blu.

#### Key
Permette di indicare la _instance_ a cui la descrizione si riferisce. Cliccando sul campo comparirà la lista delle _descriptionKeys_ inserite nelle _instances_ precedentemente create. Attraverso una selezione multipla, è possibile riferire la descrizione a più _instances_.

La compilazione del campo è 🚧 obbligatoria.

#### Description
Permette di inserire, in forma di stringa di testo libero, una descrizione discorsiva delle caratteristiche della mano (limitatamente agli interventi scrittori indicati nel campo _key_).

La compilazione del campo è obbligatoria.

🚧 Si descrivono l’aspetto generale della scrittura e lettere ed elementi grafici caratterizzanti; si segnala la presenza di note in margine di mano del copista [già indicato in instances: typologies]; si segnala l’eventuale uso di scritture diverse rispetto a quelle del testo ad uso distintivo. Si segnalano segni di paragrafatura o segni di attenzione (maniculae, schemi, ecc.), appartenenti a tutti gli effetti del progetto di copia, specificando (se ritenuto opportuno) in quali punti del testo si trovano e che funzione hanno.

#### Notes
Permette di selezionare dal menù a tendina la tipologia di intervento da descrivere, scegliendo tra iniziali, correzioni, interpunzione, abbreviazioni e compilando il relativo campo libero:

* _initials_: si specifica l’eventuale uso di iniziali al tratto con funzione significativa, con eventuali esempi ritenuti particolarmente caratterizzanti
* _corrections_: si descrive la tipologia del sistema correttivo, con eventuali esempi ritenuti particolarmente caratterizzanti.
* _punctuation_: si descrive la tipologia del sistema interpuntivo, con eventuali esempi ritenuti particolarmente caratterizzanti.
* _abbreviations: si descrive la tipologia del sistema abbreviativo, con eventuali esempi ritenuti particolarmente caratterizzanti.

La compilazione del campo è facoltativa.

#### Signs
Permette di descrivere analiticamente singoli segni grafici. 
L'elemento è replicabile. La sua compilazione è facoltativa.

⚠️ Per ogni elemento _sign_ inserito è necessario salvare cliccando sul tasto di spunta blu.

##### Type
Permette di indicare la tipologia di segno descritto. Selezionare un valore tra:

* lettera
* interpunzione
* abbreviazione
* nesso
* legamento
* altro

La compilazione del campo è obbligatoria.

##### EID
Permette di attribuire al segno un identificativo convenzionale, definito secondo le linee guida per la descrizione dei segni (es. "d onciale").  
La compilazione del campo è facoltativa.

##### Location
Permette di indicare la collocazione nel codice del segno descritto, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]], avendo cura di indicare anche la riga e la parola in cui è testimoniato il segno descritto.  
La compilazione del campo è obbligatoria.

##### Description
Permette di fornire una descrizione discorsiva del segno.  
La compilazione del campo è facoltativa.


### Subscriptions
Permette di elencare e descrivere le eventuali sottoscrizioni della mano in oggetto. L'appartenenza della sottoscrizione a una determinata _instances_ è stabilita automaticamente attraverso l'incrocio dei dati relativi a _CodLocation_.

L'elemento è replicabile per ogni singola sottoscrizione. 

⚠️ Per ogni elemento _subscription_ inserito è necessario salvare cliccando sul tasto di spunta blu.

#### Location
Permette di indicare le carte su cui è posta la sottoscrizione, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

#### Language
Permette di indicare la lingua in cui è espressa la sottoscrizione. Selezionare un valore tra:

* italiano
* latino
* greco
* latino-volgare
* altro

La compilazione del campo è obbligatoria.

#### Text
Permette di riportare il testo integrale della sottoscrizione. La sottoscrizione può anche comparire in forma di sigla, crittografia, nota di possesso, motto e va in ogni caso trascritta.

La compilazione del campo è 🚧 obbligatoria.

#### Note
Permette di aggiungere informazioni non raccolte negli altri campi del modello.

La compilazione del campo è facoltativa.

### References
Permette di registrare l'eventuale bibliografia relativa alla mano in oggetto.   

L'elemento è replicabile per ogni voce bibliografica. 

⚠️ Per ogni elemento _reference_ inserito è necessario salvare cliccando sul tasto di spunta blu.

La sezione è compilata secondo le norme definite per [[bibliography|bibliography]].



## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
