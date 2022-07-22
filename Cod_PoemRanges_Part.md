# Poem Ranges Part [poem ranges]

**Poem Ranges Part** permette di inserire alcune informazioni sulla costituzione e sull'impaginazione del testimone dei Rerum vulgarium fragmenta, quali:
* l'eventuale presenza e la tipologia della divisione in parti 🚧 ;
* l’ordine dei componimenti;
* i tipi di impaginazione.

La parte si articola in tre sezioni: ranges, layout, note.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-itinera#codpoemrangespart]].

***
Per aggiungere la **Poem Ranges Part**, selezionare **poem ranges** dal menu a tendina della scheda di riepilogo dell'item, quindi cliccare sul tasto **add part**.
***

## Ranges

### Type
Campo **obbligatorio**.

Il campo **type** permette indicare la presenza e la tipologia della divisione in parti. Un thesaurus permette la selezione tra:
* assente: la divisione in parti è assente;
* petrarchesca: la divisione in parti cade tra Rvf 263 e 264;
* non petrarchesca: la divisione in parti è presente ma non cade tra Rvf 263 e 264.

### Ranges
Campo **obbligatorio**.

Il campo **ranges** permette di registrare la sequenza dei componimenti quale è presentata dal testimone.

> La compilazione del campo deve osservare la seguente sintassi:
> * -i componimenti di Rvf sono rappresentati dal numero d’ordine secondo la redazione definitiva; 
> * -una sequenza di componimenti di Rvf può essere espressa attraverso i suoi estremi separati da trattino orizzontale (“-”); 
> * -eventuali Disperse sono indicate dal numero d’ordine secondo la silloge di Solerti seguito da “d”; 
> * -testi dei Rvf trasmessi in redazioni precedenti a quella definitiva sono indicati dal loro numero d’ordine nei Rvf seguito da “a”; 
> * -ogni elemento o intervallo di elementi è separato da spazio. 

Una volta inserita la sequenza dei componimenti, **cliccare il tasto +** alla destra del campo.  
Al di sotto del campo comparirà l'elenco delle sequenze inserite.  
🚧 è possibile modificare, modificare l'ordine, cancellare singole sequenze o inserire nuove sequenze attraverso la stringa.
  
## Layout 🚧 
La sezione **layout** permette di indicare la tipologia di impaginazione dei componimenti adottata dal testimone.

Al centro della schermata appare la lista dei componimenti secondo la selezione e l'ordine inserito nel campo range.

Il campo **layout** è un operatore che permette di attribuire ai componimenti selezionati un tipo di impaginazione, selezionando da thesaurus tra:
* 1 verso per riga
* etc.

Occorre dunque selezionare i componimenti e attribuire loro un layout.  
I componimenti possono essere selezionati automaticamente per genere metrico utilizzando il campo **presets** che funziona come filtro.  
Alternativamente, possono essere selzionati manualmente. La seleziona manuale avviene in tre modi:
* con click seleziona solo il poem cliccato;
* con shift + click se non c'e' nulla di selezionato come sopra; altrimenti aggiunge alla selezione un range dal piu' vicino a quello cliccato, privilegiando quelli a dx del click;
* con ctrl + click seleziona in aggiunta all'esistente.

Nella casella di ogni componimento è inoltre possibile aggiungere un nota premendo il tasto edit.

## Note

Il campo **note**, che consiste in una stringa di testo libero, può essere utilizzato per fornire informazioni aggiuntive rispetto ai dati inseriti nella parte, 🚧 ad es. per l’inserimento di materiale non petrarchesco o di poesie di corrispondenti all’interno della sequenza di testi dei Rvf; la segnalazione di trascrizioni interrotte; l’eventuale dipendenza dell’ordine attuale dei componimenti da guasti materiali del codice, etc.


La compilazione del campo è facoltativa.

## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
