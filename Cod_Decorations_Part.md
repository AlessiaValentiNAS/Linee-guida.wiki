# Cod Decorations Part
_Cod Decorations Part_ permette di descrivere l'apparato decorativo del manoscritto.  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#coddecorationspart]].

Per aggiungere la parte, selezionare **_decorations_** dal menu a tendina, quindi cliccare su **_add part_**. 

## Decoration 
Per ogni apparato decorativo unitario è creato un elemento _decoration_ mediante un [[editor|Editor_Brick]].

⚠️ Per ogni elemento _decoration_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Creando un elemento _decoration_ si accede a una schermata introduttiva dove è possibile in primo luogo assegnare un'identificativo univoco e un nome convenzionale all'apparato decorativo mano attraverso, rispettivamente, i campi _id_ e _name_.
🚧 La scelta dell'identificativo deve tenere conto delle regole generali di composizione degli id (questo è id, quindi unico solo nella parte); il name è arbitrario e human friendly. In ogni caso si usano nomi convenzionali "dec1".

Il campo _features_ permette di segnalare, spuntando le caselle del _thesaurus_ a scelta multipla, se la decorazione è:

* _non originale_;
* _incompleta_.

Dalla schermata introduttiva si può accedere poi alle sottosezioni _chronotopes_, _references_, _artists_ ed _elements_.

### Chronotopes
Permette di indicare data e luogo di produzione dell'apparato decorativo, secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 

La compilazione del campo è 🚧 obbligatoria (anche solo indicando una data al secolo).

⚠️ Per ogni elemento _chronotope_ inserito è necessario salvare cliccando sul tasto di spunta blu.

### References
Permette di registrare l'eventuale bibliografia relativa all'apparato decorativo.   

L'elemento è replicabile per ogni voce bibliografica. 

⚠️ Per ogni elemento _reference_ inserito è necessario salvare cliccando sul tasto di spunta blu.

La sezione è compilata secondo le norme definite per [[bibliography|bibliography]].

### Artist
Permette di inserire informazioni sul responsabile (decoratore o bottega) dell'apparato decorativo.

L'elemento è replicabile. 

⚠️ Per ogni elemento _artist_ inserito è necessario salvare cliccando sul tasto di spunta blu.

#### Type
Permette di indicare, attraverso un _thesaurus_, se la decorazione è stata realizzata da:
* _miniatore_;
* _bottega_;
* _altro_.

#### EID
Permette di attribuire un identificativo al realizzatore della decorazione, che può essere utilizzato per il collegamento con l'eventuale Item Person.

#### Name
Permette di attribuire un nome convenzionale al realizzatore.

#### Ids
Permette di collegare la scheda con eventuali risorse esterne dedicate al realizzatore (ad es. VIAF, DBI), secondo il modello [[External IDs|External_IDs_Part]].

🚧 Dal momento che i decoratori non sono oggetto di studio specifico da parte di Itinera, solo in numerati casi sarà loro dedicato un Item Person apposito; negli altri casi, se una risorsa esterna a Itinera contiene informazione specifiche sul realizzatore della decorazione, si rimanda ad esse tramite External Id.

#### Element keys
Permette di attribuire al realizzatore uno specifico elemento decorativo, utilizzando la _key_ inserita nell' _element_ interessato (cfr. infra).

#### Note
Raccoglie informazioni non esprimibili negli altri campi.

#### Styles
Permette di collegare il realizzatore della decorazione con un particolare stile decorativo o scuola.

L'elemento è replicabile.

⚠️ Per ogni elemento _style_ inserito è necessario salvare cliccando sul tasto di spunta blu.

* _Name_: il nome dello stile decorativo;
* _Chronotope_: permette di indicare l'epoca di fioritura dello stile indicato, secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 
* _Assertion_: permette di indicare la probabilità e le fonti a sostegno dell'attribuzione dell'opera del realizzatore allo stile decorativo indicato, secondo il modello [[Assertion|Assertion_Brick]].


### Elements
Questa sezione permette di descrivere singole tipologie di elementi decorativi.

Si suddivide a sua volta in tre sezioni: general, typologies, description, i cui campi variano in base alla tipologia di elemento decorativo selezionata dal menù a tendina nel campo _type_ della sottosezione _general_, scegliendo tra: pagina incipitaria, pagina decorata, illustrazione, ornamentazione, iniziali-semplici, iniziali-filigranate, iniziali-ornate, iniziali-con figura, paragrafematici, spazi bianchi, immagini estemporanee.

🚧 Ogni _element_ è provvisto dei campo _key_ e un campo _parentKey_. L'attribuzione di una _key_ permette di richiamare l'elemento prescelto. Sopra abbiamo visto che può essere richiamata nella sezione _artist_ per indicare che la responsabilità di un determinato realizzatore nell'esecuzione di un particolare elemento decorativo. Inoltre, attraverso il campo _parentKey_, è possibile indicare se un elemento già descritto costituisca il contenitori di un elemento di ordine minore.
     Ad es., una pagina incipitaria contenente un ornamentazione è normalmente descritta attraverso due elementi distinti: uno dedicato alla pagina incipitaria nel suo complesso, uno dedicato all'ornamentazione. Per indicare che l'ornamentazione fa parte del complesso decorativo della pagina incipitraria, nel campo _parentKey_ della decorazione è indicata la _key_ della pagina incipitaria.

L'elemento è replicabile.

⚠️ Per ogni elemento _element_ inserito è necessario salvare cliccando sul tasto di spunta blu.

# SONO QUI
#### Pagina incipitaria

##### General
###### Type
###### Location
###### Features
##### Key e parentKey

#### Typologies
###### Line height
###### Text relation
###### Subject
###### Techniques
###### Tools
###### Colors
###### Gildings
###### Positions

##### Description
###### Description
###### Image
###### Note





#### Illustrazione

#### Ornamentazione

#### Iniziali semplici

#### Iniziali filigranate

#### Iniziali ornate

#### Iniziali istoriate

#### Paragrafematici 

#### Spazi bianchi









Permette di indicare la collocazione di ___ secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

Permette di indicare i dati cronologici relativi a ___ secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _decoration_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
