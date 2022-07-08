# Cod Watermarks Part
_Cod Watermarks Part_ permette di identificare e descrivere le filigrane presenti nei manoscritti cartacei.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codwatermarkspart]].

Per aggiungere la parte, selezionare **_watermarks_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Watermark
Per ogni filigrana è creato un elemento _watermark_ mediante un [[editor|Editor_Brick]].

### Name
Il soggetto della filigrana. Se la filigrana è presente in un repertorio, utilizzare il nome assegnato nel repertorio di riferimento.

La compilazione del campo è obbligatoria.

### SampleRange
Permette di indicare la carta sulla quale si effetua l'identificazione e la misurazione della filigrana secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

### Ranges
Permette di indicare l'intervallo di carta sulle quali si riscontra la filigrana secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è facoltativa.

### Identifiers 🚧 
Permette di identificare la filigrana con una o più modelli presenti nei repertori, secondo il modello [[External Ids|External_IDs_Part]].
Per ogni modello è creato un elemento _ID_ mediante un [[editor|Editor_Brick]]. Il primo modello dell'elenco è considerato il modello di riferimento, da cui si desumono i dati inseriti nei campi _name_ e _chronotopes_.

* _External id_: indicare il nome del repertorio ("Briquet" o "Piccard") seguito dal numero d’ordine del modello su repertorio
corrispondente del repertorio utilizzato nella sua versione online.
* _Scope_: indicare l'indirizzo web del repertorio / la pagina web del sito del repertorio in cui è schedato il modello.
* _Tag_: permette di assegnare un'etichetta secondo logiche utili alla ricerca.
* _Assertion_: permette di esprimere il grado di somiglianza della filigrana analizzata con il modello in repertorio. Occorre compilare il solo campo _rank_: 
   * 1, ovvero “identico a”, in caso di perfetta corrispondenza tra la filigrana e il modello su repertorio;
   * 2, ovvero “simile a”, quando la filigrana si avvicina con buona approssimazione al modello su repertorio;
   * 3, ovvero “variante di”, quando la filigrana è riportabile a un tipo presente sul repertorio pur presentando differenze nella forma e nelle dimensioni.

La compilazione del campo è facoltativa (ma consigliata in caso di attestazione della filigrana su repertorio).

### Size
Per esprimere le dimensioni della filigrana spuntare la casella _has size_.

Le dimensioni di altezza, larghezza e spessore sono inserite in millimetri attraverso [[il modello Physical Size|PhysicalSize_Brick]].

La compilazione del campo è facoltativa.

### Chronotope 
Permette di indicare data e luogo della filigrana secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. I dati inseriti devono coincidere con quelli indicati nel modello di riferimento.

La compilazione del campo è facoltativa.

### Description
Descrizione più approfondita del soggetto della filigrana: descrivere il motivo della filigrana, eventuali particolarità o differenze rispetto al repertorio.

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _watermark_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
