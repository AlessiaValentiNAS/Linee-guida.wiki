# Cod Material Description Part
_Cod Material Description Part_ permette di inserire alcune informazioni relative agli aspetti materiali del manoscritto o, se composito o fattizio, delle singole unità codicologiche. La parte è deputata anche alla descrizione degli elementi palinsesti. 

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codmaterialdscpart]].

Per aggiungere la parte, selezionare **_material_** dal menu a tendina, quindi cliccare su **_add part_**.  


## Units
Per ogni unità codicologica è creato un elemento _unit_ mediante [[editor|Editor_Brick]].
Se il manoscritto è unitario, è creato un unico elemento _unit_.

⚠️ 🚧 ⚠️ ⚠️ 🚧 ⚠️⚠️ 🚧 ⚠️
Non abbiamo previsto di misurare le dimensioni del codice (non della legatura): andrà subordinata alla unit ed espressa con [[il modello Physical Size|PhysicalSize_Brick]].
⚠️ 🚧 ⚠️⚠️ 🚧 ⚠️⚠️ 🚧 ⚠️

### Eid
Rappresenta l'identificativo dell'unità codicologica, che può essere richiamato come riferimento interno in altre sezioni descrittive (_parts_) dell' _item_ descritto. È possibile utilizzare formulazioni convenzionali (es. "u.c. 1", "sez. 1").

La compilazione del campo è facoltativa.

### Tag
Permette di inserire un'etichetta descrittiva utile ai fini della ricerca.

La compilazione del campo è facoltativa.

### Material
Permette di indicare la materia scrittoria del manoscritto o dell'unità codicologica. Un thesaurus permette di selezionare tra:
* _membr._: per manoscritti membranacei o unità codicologiche membranacee;
* _cart._: per manoscritti cartacei o unità codicologiche cartacee;
* _misto_: per per manoscritti o unità codicologiche in cui si riscontra la presenza sia di fogli cartacei che membranacei;

La compilazione del campo è obbligatoria.

### NoGregory
Il flag viene spuntato nel caso in cui la regola di Gregory non sia rispettata.

La compilazione del campo è riservata ai manoscritti membranacei.

### Format
Permette di indicare, nel caso sia cartaceo, il formato del manoscritto o dell'unità codicologica. Un thesaurus permette di selezionare tra:
* _---_ (per i manoscritti membranacei);
* _in-folio_;
* _in-4°_;
* _in-8°_;
* _in-16°_;
* _altro_.

La compilazione del campo è obbligatoria.

### State
Permette di indicare lo stato di conservazione del manoscritto o dell'unità codicologica. Un thesaurus permette di selezionare tra:
* _ottimo_;
* _buono_;
* _discreto_;
* _precario_;
* _pessimo_.

La compilazione del campo è obbligatoria.

### Range
Permette di indicare l'intervallo di carte di ciascuna unità codicologica secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

Nel caso di manoscritto unitario si indicano la prima e l'ultima carta del codice (escluse le carte di guardia).

La compilazione del campo è obbligatoria.

### Chronotopes
Permette di indicare la data e il luogo di produzione del manoscritto o dell'unità codicologica secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]].

⚠️ Per manoscritti datati esprimere indicare "datato" nel campo _tag_ di _date_. L'eventuale sottoscrizione del copista è descritta e riportata nella [[sezione Subscriptions di Cod Hands Part|inserisci link a sezione Subscriptions]].

🚧 Per specifiche sul luogo vedi vecchie LG; per tassonomia localizzazioni decidi e intervieni su Asserted Chronotope

La compilazione del campo è obbligatoria.

### Note
Si raccolgono qui dati e informazioni che non è possibile inserire ricorrendo ai modelli. In questo campo è possibile segnalare l’eventuale presenza di carte danneggiate (con indicazione della posizione e della tipologia del danneggiamento) e di eventuali carte sciolte.

La compilazione del campo è facoltativa.

### ⚠️ Save
Per ogni elemento _unit_ inserito è necessario salvare cliccando sul tasto di spunta blu.


## Palimpsests
Per ogni palinsesto o, eventualmente, per gruppi di carte palinseste (di comune provenienza) è creato un elemento _palimpsest_ mediante [[editor|Editor_Brick]].

### Range
Permette di indicare la collocazione della carta palinsesta o del gruppo di carte palinseste secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

### Chronotopes
Permette di indicare i dati cronologici relativi alla _scriptio inferior_ secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]].

La compilazione del campo è obbligatoria.

### Note
Si raccolgono qui dati e informazioni che non è possibile inserire ricorrendo ai modelli. In questo campo è possibile fornire una breve caratterizzazione della _scriptio inferior_, specificando il tipo di documento e le caratteristiche generali della scrittura.

La compilazione del campo è facoltativa.


### ⚠️ Save
Per ogni elemento _palimpsest_ inserito è necessario salvare cliccando sul tasto di spunta blu.


## ⚠️ Save
Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
