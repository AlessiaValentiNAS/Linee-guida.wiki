# Cod Content Part
_Cod Content Part_ permette di elencare e descrivere le opere contenute del manoscritto.

Per aggiungere la parte, selezionare **_contents_** dal menu a tendina, quindi cliccare su **_add part_**. 

## Content 
Per ogni opera è creato un elemento _content_ mediante un [[editor|Editor_Brick]].

### Eid
L'identificativo dell'opera, secondo le linee guida definite per gli [[identificativi|EID_brick]].


eid (string)
range* (CodLocationRange)
states* (string[]) T:cod-content-states
title* (string)
location (string)
author id
claimedAuthor (string)
claimedTitle (string)
tag (string) T:cod-content-tags
note (string)
incipit (string)
explicit (string)


annotations (CodContentAnnotation[]):
type* (string) T:cod-content-annotation-types
range* (CodLocationRange)
incipit* (string)
explicit* (string)
text* (string)

Permette di indicare la collocazione di ___ secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].

Permette di indicare i dati cronologici relativi a ___ secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]].

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _content_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.

