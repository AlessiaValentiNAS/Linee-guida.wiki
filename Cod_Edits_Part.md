# Cod Edits Part
_Cod Edits Part_ permette di descrivere gli interventi scrittori successivi alla copia del codice.  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codeditspart]].

Per aggiungere la parte, selezionare **_edits_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Edit
Per ogni testo collegato è creato un elemento _edit_ mediante un [[editor|Editor_Brick]].

⚠️ Per ogni elemento _edit_ inserito è necessario salvare cliccando sul tasto di spunta blu.

### EID
Permette di attribuire un identificativo arbitrario all'intervento scrittorio. Questo potrà essere utilizzato per collegare l'intervento a un evento relativo alla storia del manoscritto.
   
     Se sul codice è presente una nota di possesso che permette di stabilire che il codice è stato posseduto da un personaggio noto, procedo in questo modo:
     Nella parte Edits registro, trascrivo e descrivo la nota di possesso. A questa sarà attribuito un EID. Quando compilo la parte Historical Events creerò un evento "possesso" che avrà come Related Entities il possessore del codice (type: posseduto da) e l'EID dell'Edit in questione (type: testimoniato da).

### Type
Permette di indicare la tipologia dell'intervento scrittorio. Un _thesurus_ permette di selezionare uno o più valori tra:

* _testo avventizio_;
* _postille/annotazioni_;
* _commento_;
* _correzioni_;
* _integrazione_;
* _rubriche_;
* _segni paragrafematici_;
* _titoli correnti_;
* _segni di attenzione_;
* _nota di possesso_;
* _indici_;
* _disegno_;
* _altro_.

La compilazione del campo è obbligatoria.

### Tag
Permette di attribuire un'etichetta secondo logiche utili alla ricerca. 

La compilazione del campo è obbligatoria.

### Location
Permette di indicare la localizzazione sul codice dell'intervento, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

### Techniques
Permette di indicare la tecnica con la quale è stato eseguito l'intervento. Un _thesurus_ permette di selezionare uno o più valori tra:
* _inchiostro_;
* _lapis_;
* _altro_.

La compilazione del campo è facoltativa.




#### Colors
Permette di indicare il colore dell'inchiostro utilizzato per l'intervento scrittorio. Un _thesurus_ permette di selezionare uno o più valori tra:

* _bruno scuro_;
* _bruno chiaro_;
* _rosso_;
* _blu_;
* _altro_.

La compilazione del campo è facoltativa.

#### Chronotopes
Permette di indicare i dati cronologici relativi all'intervento scrittorio, secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 
Se la datazione è deriva da una sottoscrizione (registrata nella sezione _subscriptions_), nel _tag_ relativo a _place_ e/o a _date_ si indica "sottoscrizione".

La compilazione del campo è 🚧 obbligatoria (anche solo indicando una data al secolo).

#### Images
Permette di allegare immagini dell'intervento scrittorio, attraverso il modello ?.


### Descriptions
Ospita la descrizione dettagliata di uno o più interventi scrittori.

L'elemento è replicabile.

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
Permette di descrivere analiticamente singoli segni grafici. Per ogni segno sono disponibili i seguenti campi:
* _type_: permette di indicare la tipologia di segno descritto, selezionando da _thesaurus_ tra:
   * _lettera_;
   * _interpunzione_;
   * _abbreviazione_;
   * _nesso_;
   * _legamento_;
   * _altro_;
* _EID_: un identificativo convenzionale, definito secondo le linee guida per la descrizione dei segni (es. "d onciale");
* _location_: la collocazione nel codice del segno descritto, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]], avendo cura di indicare anche la riga e la parola in cui è testimoniato il segno descritto;
* _description_: una descrizione discorsiva del segno.

La compilazione del campo è facoltativa.

L'elemento è replicabile.

⚠️ Per ogni elemento _sign_ inserito è necessario salvare cliccando sul tasto di spunta blu.


### Subscriptions
Permette di elencare e descrivere le eventuali sottoscrizioni della mano in oggetto. L'appartenenza della sottoscrizione a una determinata _instances_ è stabilita automaticamente attraverso l'incrocio dei dati relativi a _CodLocation_.

L'elemento è replicabile per ogni singola sottoscrizione. 

⚠️ Per ogni elemento _subscription_ inserito è necessario salvare cliccando sul tasto di spunta blu.

#### Location
Permette di indicare le carte su cui è posta la sottoscrizione, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

#### Language
Permette di indicare la lingua in cui è espressa la sottoscrizione, selezionando da _thesaurus_ tra:

* _italiano_;
* _latino_;
* _greco_;
* _latino-volgare_;
* _altro_.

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
