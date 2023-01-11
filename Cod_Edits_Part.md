# Cod Edits Part
**Edits Part** permette di descrivere gli interventi scrittori successivi alla copia del codice.  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codeditspart]].

Per aggiungere la parte, selezionare **_edits_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Edit
Per ogni intervento scrittorio è creato un elemento _edit_ mediante un [[editor|Editor_Brick]].

⚠️ Per ogni elemento _edit_ inserito è necessario salvare cliccando sul tasto di spunta blu.

### EID
Permette di attribuire un identificativo arbitrario all'intervento scrittorio. Questo potrà essere utilizzato per collegare l'intervento a un evento relativo alla storia del manoscritto.
   
🚧      Se sul codice è presente una nota di possesso che permette di stabilire che il codice è stato posseduto da un personaggio noto, procedo in questo modo:
     Nella parte Edits registro, trascrivo e descrivo la nota di possesso. A questa sarà attribuito un EID. Quando compilo la parte Historical Events creerò un evento "possesso" che avrà come Related Entities il possessore del codice (type: posseduto da) e l'EID dell'Edit in questione (type: testimoniato da). 🚧 

### Type
Permette di indicare la tipologia dell'intervento scrittorio. Selezionare uno o più valori tra:

* testo avventizio
* postille/annotazioni
* commento
* correzioni
* integrazione
* rubriche
* segni paragrafematici
* titoli correnti
* segni di attenzione
* nota di possesso
* indici
* disegno
* altro

La compilazione del campo è 🚧  obbligatoria.

### Tag
Permette di attribuire un'etichetta secondo logiche utili alla ricerca. 

La compilazione del campo è obbligatoria.

### Location
Permette di indicare la localizzazione sul codice dell'intervento, secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

La compilazione del campo è obbligatoria.

### Techniques
Permette di indicare la tecnica con la quale è stato eseguito l'intervento. Selezionare uno o più valori tra:
* inchiostro
* lapis
* altro

La compilazione del campo è facoltativa.


### Datation
Permette di indicare l'epoca dell'intervento scrittorio, secondo il sottomodello _date_ del modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 

### Language
Permette di indicare la lingua dell'intervento. Selezionando un valore tra:

*  \---
* inglese
* francese
* tedesco
* greco
* neogreco
* italiano
* latino
* latino-volgare
* spagnolo
* altro

La compilazione del campo è obbligatoria.


### Colors
Permette di indicare il colore dell'inchiostro utilizzato per l'intervento scrittorio. Selezionare uno o più valori tra:

* bruno scuro
* bruno chiaro
* rosso
* blu
* altro

La compilazione del campo è facoltativa.

### Description
Permette di inserire una descrizione discorsiva dell'intervento, sia nei suoi aspetti grafici che contenutistici.

La compilazione del campo è facoltativa.

### Text
Permette di riportare il testo integrale (nel caso, ad esempio, di note di possesso) o un estratto dell'intervento. 

La compilazione del campo è facoltativa.

### References
Permette di registrare l'eventuale bibliografia relativa all'intervento scrittorio in oggetto, secondo le norme definite per [[bibliography|bibliography]].

L'elemento è replicabile per ogni voce bibliografica. 

La compilazione del campo è facoltativa.


## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
