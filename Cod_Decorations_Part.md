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

Si suddivide a sua volta in tre sezioni: general, typologies, description. I campi presenti in queste sezioni variano in base alla tipologia di elemento decorativo selezionata dal menù a tendina nel campo _type_ della sottosezione _general_. 
Il campo _type_ permette di selezionare tra:

* _pagina incipitaria_;
* _illustrazione_;
* _ornamentazione_;
* _iniziali-semplici_;
* _iniziali-filigranate_;
* _iniziali-ornate_;
* _iniziali-istoriate_;
* _paragrafematici_;
* _spazi bianchi_.

L'elemento è replicabile.

⚠️ Per ogni elemento _element_ inserito è necessario salvare cliccando sul tasto di spunta blu.

⚠️  Ogni _element_ è provvisto dei campo _key_ e un campo _parentKey_. L'attribuzione di una _key_ permette di richiamare l'elemento prescelto. Sopra abbiamo visto che può essere richiamata nella sezione _artist_ per indicare che la responsabilità di un determinato realizzatore nell'esecuzione di un particolare elemento decorativo. Inoltre, attraverso il campo _parentKey_, è possibile indicare se un elemento già descritto costituisca il contenitori di un elemento di ordine minore.
     Ad es., una pagina incipitaria contenente un ornamentazione è normalmente descritta attraverso due elementi distinti: uno dedicato alla pagina incipitaria nel suo complesso, uno dedicato all'ornamentazione. Per indicare che l'ornamentazione fa parte del complesso decorativo della pagina incipitaria, nel campo _parentKey_ della decorazione è indicata la _key_ della pagina incipitaria.

⚠️ Gli spazi bianchi sono trattati in due modi diversi: se non è possibile individuare a quale elemento decorativo corrispondevano, si crea un elemento apposito, selezionando _spazi bianchi_ nel _thesaurus_ del campo _type_; se è invece possibile ricollegarli ad un elemento decorativo (ad es. uno spazio bianco in una serie di iniziali), non viene creato un elemento autonomo ma sono registrati nell'elemento decorativo corrispondente spuntando il flag _spazi bianchi_ nel _thesaurus_ del campo _features_.


#### Pagina incipitaria

##### General

###### Type
Nel _thesaurus_ è selezionata la voce _pagina incipitaria_.

###### Count
Permette di indicare il numero di elementi decorativi dello stesso tipo che sono descritti nell' _element_. Per la pagina incipitaria il campo è normalmente lasciato vuoto, dal momento che ciascuna è, di norma, descritta singolarmente.

###### Location
Permette di indicare la collocazione della pagina incipitaria secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

###### Features
Permette di indicare alcune caratteristiche della pagina incipitaria. Un _thesurus_ permette di selezionare uno o più valori tra:

* _spazi bianchi_: la pagina incipitaria contiene sezioni lasciate bianco;
* _bozza_: la pagina incipitaria o una sua parte è a un livello di elaborazione incompleto;
* _illustrazione_: la pagina incipitaria include illustrazioni;
* _ornamentazione_: la pagina incipitaria include ornamentazioni;
* _iniziali_: la pagina incipitaria include lettere iniziali.

La compilazione del campo è facoltativa.

##### Key e parentKey
Vedi sopra.

#### Typologies

###### Text relation
Permette di descrivere in forma di testo libero l’eventuale relazione tra testo e immagini presenti sulla pagina incipitaria.

###### Subject
Permette di descrivere eventuali soggetti figurativi presenti sulla pagina incipitaria.

###### Techniques
Permette di indicare la tecnica con la quale è realizzato la pagina incipitaria. Un _thesurus_ permette di selezionare uno o più valori tra:

* _acquerello_;
* _tempera_;
* _inchiostro_;
* _altro_.

La compilazione del campo è facoltativa.

###### Tools
Permette di indicare lo strumento con il quale è realizzato la pagina incipitaria. Un _thesurus_ permette di selezionare uno o più valori tra:

* _penna_;
* _pennello_;
* _altro_.

La compilazione del campo è facoltativa.


###### Colors
Permette di indicare i colori utilizzati nella realizzazione della pagina incipitaria. Un _thesurus_ permette di selezionare uno o più valori tra:

* _blu_;
* _rosso_;
* _verde_;
* _giallo_;
* _bianco_;
* _viola_;
* _turchese_;
* _altro_.

La compilazione del campo è facoltativa.

###### Gildings
Permette di indicare la presenza di doratura e di specificare la tecnica con cui è realizzata. Un _thesurus_ permette di selezionare uno o più valori tra:

* _foglia_;
* _polvere_.

La compilazione del campo è facoltativa.
          
##### Description

###### Description
Permette di descrivere l'elemento decorativo nel suo complesso, attraverso un campo a testo libero.

###### Image
Permette di allegare una o più immagini dell'elemento decorativo, secondo il modello ???.

###### Note
Si raccolgono qui dati e informazioni relativi all'elemento decorativo che non è possibile inserire altrove


#### Illustrazione

##### General

###### Type
Nel _thesaurus_ è selezionata la voce _illustrazione_.

###### Count
Permette di indicare il numero di elementi decorativi dello stesso tipo che sono descritti nell' _element_. Per l'illustrazione il campo è normalmente lasciato vuoto, dal momento che ciascuna è, di norma, descritta singolarmente.

###### Location
Permette di indicare la collocazione dell'illustrazione secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

###### Features
Permette di indicare alcune caratteristiche dell'elemento decorativo [SPECIFICA]. Un _thesurus_ permette di selezionare uno o più valori tra:

* _spazi bianchi_: l'illustrazione contiene sezioni lasciate bianco;
* _bozza_: l'illustrazione o una sua parte è a un livello di elaborazione incompleto;

La compilazione del campo è facoltativa.

##### Key e parentKey
Vedi sopra.

#### Typologies

##### Typologies
Permette di indicare la tipologia di illustrazione. Un _thesurus_ permette di selezionare uno o più valori tra:

* _miniatura_;
* _disegno_;
* _tabellare_;
* _papyrus style_.

La compilazione del campo è facoltativa.

###### Text relation
Permette di descrivere in forma di testo libero l’eventuale relazione tra testo e illustrazione.

###### Subject
Permette di descrivere i soggetti figurativi dell'illustrazione.


###### Techniques
Permette di indicare la tecnica con la quale è realizzata l'illustrazione. Un _thesurus_ permette di selezionare uno o più valori tra:

* _acquerello_;
* _tempera_;
* _inchiostro_;
* _altro_.

La compilazione del campo è facoltativa.

###### Tools
Permette di indicare lo strumento con il quale è realizzata l'illustrazione. Un _thesurus_ permette di selezionare uno o più valori tra:

* _penna_;
* _pennello_;
* _altro_.

La compilazione del campo è facoltativa.


###### Colors
Permette di indicare i colori utilizzati nella realizzazione dell'illustrazione. Un _thesurus_ permette di selezionare uno o più valori tra:

* _blu_;
* _rosso_;
* _verde_;
* _giallo_;
* _bianco_;
* _viola_;
* _turchese_;
* _altro_.

La compilazione del campo è facoltativa.

###### Gildings
Permette di indicare la presenza di doratura e di specificare la tecnica con cui è realizzata. Un _thesurus_ permette di selezionare uno o più valori tra:

* _foglia_;
* _polvere_.

La compilazione del campo è facoltativa.


###### Positions
Permette di indicare la posizione dell'illustrazione sulla pagina. Un _thesurus_ permette di selezionare uno o più valori tra:

* _a piena pagina_;
* _intercalata_;
* _intercolumnio_;
* _margine est._;
* _margine int._;
* _margine sup._;
* _margine inf._;
* _altro_.

   


La compilazione del campo è facoltativa.

###### Description
Permette di descrivere l'elemento decorativo nel suo complesso, attraverso un campo a testo libero.

###### Image
Permette di allegare una o più immagini dell'elemento decorativo, secondo il modello ???.

###### Note
Si raccolgono qui dati e informazioni relativi all'elemento decorativo che non è possibile inserire altrove


***********************************************************************































****************************************++

#### Ornamentazione

#### Illustrazione

##### General

###### Type
Nel _thesaurus_ è selezionata la voce _illustrazione_.

###### Count
Permette di indicare il numero di elementi decorativi dello stesso tipo che sono descritti nell' _element_. Per l'illustrazione il campo è normalmente lasciato vuoto, dal momento che ciascuna è, di norma, descritta singolarmente.

###### Location
Permette di indicare la collocazione dell'illustrazione secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

###### Features
Permette di indicare alcune caratteristiche dell'elemento decorativo [SPECIFICA]. Un _thesurus_ permette di selezionare uno o più valori tra:

* _spazi bianchi_: la pagina incipitaria contiene sezioni lasciate bianco;
* _bozza_: la pagina incipitaria o una sua parte è a un livello di elaborazione incompleto;
* __;
* __;
* __;
* __;
* __;
* __;
* __;

              {
                "id": "orn.blank",
                "value": "spazio bianco"
              },
              {
                "id": "orn.sketch",
                "value": "bozza"
              },
              {
                "id": "ini-pla.blank",
                "value": "spazio bianco"
              },
              {
                "id": "ini-pla.sketch",
                "value": "bozza"
              },
              {
                "id": "ini-pla.guide",
                "value": "lettere guida"
              },
              {
                "id": "ini-wat.blank",
                "value": "spazio bianco"
              },
              {
                "id": "ini-wat.sketch",
                "value": "bozza"
              },
              {
                "id": "ini-wat.guide",
                "value": "lettere guida"
              },
              {
                "id": "ini-orn.blank",
                "value": "spazio bianco"
              },
              {
                "id": "ini-orn.sketch",
                "value": "bozza"
              },
              {
                "id": "ini-orn.guide",
                "value": "lettere guida"
              },
              {
                "id": "ini-fig.blank",
                "value": "spazio bianco"
              },
              {
                "id": "ini-fig.sketch",
                "value": "bozza"
              },
              {
                "id": "ini-fig.guide",
                "value": "lettere guida"
              },
              {
                "id": "par.blank",
                "value": "spazio bianco"
              },
              {
                "id": "par.sketch",
                "value": "bozza"
              }
            ]

La compilazione del campo è facoltativa.
NB: SPAZI BIANCHI

##### Key e parentKey

#### Typologies

##### Typologies
Permette di indicare la tipologia dell'elemento decorativo MODIFICA. Un _thesurus_ permette di selezionare uno o più valori tra:

* _miniatura_;
* _disegno_;
* _tabellare_;
* _papyrus style_;
* __;
* __;
* __;

"id": "cod-decoration-element-typologies@en",

               {
                  "id": "orn.frieze-fig",
                  "value": "fregio con figura"
                },
                {
                  "id": "orn.frieze-orn",
                  "value": "fregio ornato"
                },
                {
                  "id": "orn.coat",
                  "value": "stemma"
                },
                {
                  "id": "orn.tab",
                  "value": "tabula ansata"
                },
                {
                  "id": "orn.other",
                  "value": "altro"
                },
                {
                  "id": "ini-orn.zoomrp",
                  "value": "zoomorfa"
                },
                {
                  "id": "ini-orn.phytomrp",
                  "value": "fitomorfa"
                },
                {
                  "id": "ini-orn.anthropomrp",
                  "value": "antropomorfa"
                },
                {
                  "id": "ini-orn.prism",
                  "value": "prismatica"
                },
                {
                  "id": "ini-orn.tendrils",
                  "value": "bianchi girari"
                },
                {
                  "id": "ini-orn.kaleidoscopic",
                  "value": "caleidoscopica"
                },
                {
                  "id": "ini-orn.geometric",
                  "value": "geometrica"
                },
                {
                  "id": "ini-orn.other",
                  "value": "altro"
                },
                {
                  "id": "par.run-heads",
                  "value": "titoli correnti"
                },
                {
                  "id": "par.rubrication",
                  "value": "rubricatura"
                },
                {
                  "id": "par.paragraph",
                  "value": "segni di paragrafo"
                },
                {
                  "id": "par.cartulation",
                  "value": "cartulazione"
                },
                {
                  "id": "par.other",
                  "value": "altro"
                }
              ]

La compilazione del campo è facoltativa.
###### Line height

###### Text relation
Permette di descrivere in forma di testo libero l’eventuale relazione tra testo e immagini presenti sulla pagina incipitaria.

###### Subject
Permette di descrivere eventuali soggetti figurativi presenti sulla pagina incipitaria.

###### Techniques
Permette di indicare la tecnica con la quale è realizzato l'elemento decorativo. Un _thesurus_ permette di selezionare uno o più valori tra:

* _acquerello_;
* _tempera_;
* _inchiostro_;
* _altro_.

La compilazione del campo è facoltativa.

###### Tools
Permette di indicare lo strumento con il quale è realizzato l'elemento decorativo. Un _thesurus_ permette di selezionare uno o più valori tra:

* _penna_;
* _pennello_;
* _altro_.

La compilazione del campo è facoltativa.


###### Colors
Permette di indicare i colori utilizzati nella realizzazione della pagina incipitaria. Un _thesurus_ permette di selezionare uno o più valori tra:

* _blu_;
* _rosso_;
* _verde_;
* _giallo_;
* _bianco_;
* _viola_;
* _turchese_;
* _altro_.

La compilazione del campo è facoltativa.

###### Gildings
Permette di indicare la presenza di doratura e di specificare la tecnica con cui è realizzata. Un _thesurus_ permette di selezionare uno o più valori tra:

* _foglia_;
* _polvere_.

La compilazione del campo è facoltativa.


###### Positions
Permette di indicare la posizione dell'elemento decorativo [SPECIFICA]. Un _thesurus_ permette di selezionare uno o più valori tra:

* __;
* __;
* __;

                },
                {
                  "id": "ini-pla.aligned",
                  "value": "allineata"
                },
                {
                  "id": "ini-pla.inside",
                  "value": "annegata"
                },
                {
                  "id": "ini-pla.hanging",
                  "value": "sporgente"
                },
                {
                  "id": "ini-wat.aligned",
                  "value": "allineata"
                },
                {
                  "id": "ini-wat.hanging",
                  "value": "sporgente"
                },
                {
                  "id": "ini-wat.inside",
                  "value": "annegata"
                },
                {
                  "id": "ini-orn.aligned",
                  "value": "allineata"
                },
                {
                  "id": "ini-orn.hanging",
                  "value": "sporgente"
                },
                {
                  "id": "ini-orn.inside",
                  "value": "annegata"
                },
                {
                  "id": "ini-fig.aligned",
                  "value": "allineata"
                },
                {
                  "id": "ini-fig.hanging",
                  "value": "sporgente"
                },
                {
                  "id": "ini-fig.inside",
                  "value": "annegata"
                },
                {
                  "id": "orn.-",
                  "value": ""
                },
                {
                  "id": "par.-",
                  "value": ""
                }
              ]
            },

La compilazione del campo è facoltativa.

###### Description
Permette di descrivere l'elemento decorativo nel suo complesso, attraverso un campo a testo libero.

###### Image
Permette di allegare una o più immagini dell'elemento decorativo, secondo il modello ???.

###### Note
Si raccolgono qui dati e informazioni relativi all'elemento decorativo che non è possibile inserire altrove


***********************************************************************

#### Iniziali semplici

#### Iniziali filigranate

#### Iniziali ornate

#### Iniziali istoriate

#### Paragrafematici 

#### Spazi bianchi









## Save ⚠️ 

Per ogni elemento _decoration_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
