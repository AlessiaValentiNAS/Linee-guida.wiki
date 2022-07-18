# Cod Hands Part
_Cod Hands Part_ permette di descrivere le mani presenti sul manoscritto.  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codhandspart]].

Per aggiungere la parte, selezionare **_hands_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Hand

Per ogni mano è creato un elemento _hand_ mediante un [[editor|Editor_Brick]]. L'elemento _hand_ è creato per ogni mano individuabile nel codice; se la mano è responsabile di più interventi scrittori distinti, questi sono tutti espressi all'interno di uno stesso elemento _hand_ come _instances_ distinte.

Creando un elemento _hand_ si accede a una schermata introduttiva dove è possibile in primo luogo assegnare un'identificativo univoco e un nome alla mano attraverso, rispettivamente, i campi _eid_ e _name_.
🚧 La scelta dell'identificativo deve tenere conto delle regole generali di composizione degli EID (questo è eid, quindi unico? o unico nella parte?); il name è arbitrario e human friendly. In ogni caso si usano nomi convenzionali "mano 1", "copista a", o nome di copista quando noto (in questo caso l'EID permetterà il collegamento con l'eventuale Item Person collegato).

Una volta stabiliti gli identificativi della mano è possibile procedere alla compilazione delle sottosezioni:

* _descriptions_: ospita la descrizione dettagliata dei singoli interventi scrittori;
* _instances_: indica l'estensione e le caratteristiche generali dei singoli interventi scrittori;
* _subscriptions_: permette di elencare e descrivere le eventuali sottoscrizioni della mano in oggetto;
* _references_: permette di registrare l'eventuale bibliografia relativa alla mano in oggetto.

Ciascuna di queste sezioni permette la creazione di elementi replicabili (ad es. un elemento _subscriptions_ per ogni sottoscrizione della stessa mano). È consigliabile compilare per prima cosa la sezione _instance_. Con _instance_ si indica ogni distinto intervento scrittorio effettuato da una stesso mano: 🚧 

     Non è stabilito un criterio univoco per l'individuazione delle diverse _instances_.
     Una sezione di codice trascritta da un unico copista che non presenti sostanziali differenze di scrittura può essere espressa come un'unica _instance_.
     Se invece in una porzione di codice trascritta da una stessa mano sono individuabili differenze formali nella scrittura (ad es. mutamento di tipologia grafica), o sono ricostruibili fasi di copia distinte cronologicamente e logicamente (come l'apposizione, da parte del copista stesso, di elementi paratestuali come rubriche, postille, commenti), queste sono espresse come _instances_ differenti.
     In ogni caso, la creazione di _instances_ rimane a discrezione del compilatore, dipendendo, da un lato, dalla presenza di segni che permettono di distinguere i singoli atti scrittori, dall'altro dal grado di approfondimento con cui si vuole descrivere la mano.

Ad ogni _instance_ corrisponde almeno una _description_. Se nella sezione _instances_ si precisa la localizzazione sul codice dell'intervento scrittori e si presentano alcune informazioni di carattere generale (tipologia grafico, tipo di intervento scrittorio, colore dell'inchiostro, dati cronotopici dell'atto di copia), nella sezione _description_ è possibile fornire una descrizione più approfondita, fino al livello dei singoli segni. 
      Una _instance_ andrà collegata necessariamente a una _description_. 
      È possibile comunque riferirsi ad un'unica _description_ per più _instances_, quando queste non presentino evidenti divergenze formali (o quando la _description_ sia abbastanza generica da comprenderle tutte).
     

     



L'elemento _hand_ è creato per ogni mano individuabile nel codice; se la mano è responsabile di più interventi scrittori distinti, questi sono tutti espressi all'interno di uno stesso elemento _hand_ come _instances_ distinte.

Permette di indicare la collocazione di ___ secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

Permette di indicare i dati cronologici relativi a ___ secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _hand_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
