# Cod Bindings Part
_Cod Bindings Part_ permette di descrivere la legatura corrente del manoscritto. La parte consente, inoltre, di registrare eventuali legature precedenti, quando note, o di indicare l'assenza di legatura.

Per aggiungere la parte, selezionare **_bindings_** dal menu a tendina, quindi cliccare su **_add part_**.  

## Binding
Per ogni legatura è creato un elemento _binding_ mediante [[editor|Editor_Brick]].

### Tag
Permette di indicare se l'elemento aggiunto corrisponde alla legatura attuale, a una legatura precedente, oppure se il manoscritto è privo di legatura. Dal thesaurus è possibile selezionare:
* _attuale_;
* _precedente_;
* _assente_.

### Cover

### Board

tag (string) T:cod-binding-tags
coverMaterial* (string) T:cod-binding-cover-materials
boardMaterial* (string) T:cod-binding-board-materials
chronotope* (AssertedChronotope) T:chronotope-tags, T:assertion-tags, T:doc-reference-types, T:doc-reference-tags
size (PhysicalSize) T:physical-size-tags, T:physical-size-dim-tags, T:physical-size-units
description (string)

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _binding_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
