# Cod Bindings Part
_Cod Bindings Part_ permette di descrivere la legatura corrente del manoscritto. La parte consente, inoltre, di registrare eventuali legature precedenti, quando note, o di indicare l'assenza di legatura.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codbindingspart]].

Per aggiungere la parte, selezionare **_bindings_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Binding
Per ogni legatura è creato un elemento _binding_ mediante [[editor|Editor_Brick]].

### Tag
Permette di indicare se l'elemento aggiunto corrisponde alla legatura attuale, a una legatura precedente, oppure se il manoscritto è privo di legatura. Dal thesaurus è possibile selezionare:
* _attuale_;
* _precedente_;
* _assente_.

La compilazione del campo è facoltativa. Se non specificato la segnatura inserita sarà interpretata come quella attuale.

### Cover
Permette di indicare il materiale di copertura. Dal thesaurus è possibile selezionare:
* _---_ (selezionare sempre in caso di legatura con _tag_ = _assente_);
* _pelle_;
* _cuoio_;
* _membrana_;
* _velluto_;
* _tessuto_;
* _carta_;
* _altro_.

La compilazione del campo è obbligatoria.

### Board
Permette di indicare il materiale del supporto. Dal thesaurus è possibile selezionare:
* _---_ (selezionare sempre in caso di legatura con _tag_ = _assente_);
* _legno_;
* _cartone_;
* _altro_.

La compilazione del campo è obbligatoria.

### Size
Per esprimere le dimensioni della legatura spuntare la casella _has size_.

Le dimensioni di altezza, larghezza e spessore sono inserite in millimetri attraverso [[il modello Physical Size|PhysicalSize_Brick]].

La compilazione del campo è facoltativa.

### Description
Permette di fornire una sommaria descrizione della legatura. 

È possibile descrivere la decorazione e segnalare la presenza del titolo o di altre indicazioni (manoscritte o a stampa) impresse sul materiale di copertura. Indicare il materiale ed eventualmente la datazione approssimativa delle controguardie. 🚧 In caso di restauro, si indica in maniera generica la tipologia dell’intervento (ex. legatura di restauro con reimpiego della coperta in marocchino) e l’anno dello stesso, rimandando alla sezione Storia del codice per una descrizione più dettagliata.
🚧 altre info su Assunti

La compilazione del campo è facoltativa.

### Chronotope
Permette di indicare la data e il luogo della legatura secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]].

La compilazione del campo è obbligatoria.

## Save ⚠️ 

Per ogni elemento _binding_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
