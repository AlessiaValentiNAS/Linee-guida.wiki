# Poem Ranges Part

**Poem Ranges Part** permette di inserire informazioni su alcune caratteristiche del testimone dei _Rerum vulgarium fragmenta_, quali:
* l'eventuale presenza della divisione dell'opera in due parti;
* l’ordine dei componimenti;
* la tipologia di impaginazione.

La parte si articola in tre sezioni: ranges, layout, note.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-itinera#codpoemrangespart]].

***
Per aggiungere la **Poem Ranges Part**, selezionare **poem ranges** dal menu a tendina della scheda di riepilogo dell'item, quindi cliccare sul tasto **add part**.
***

## Ranges

### Type

Permette di indicare se l'opera presenta divisione in due parti e se essa coincida con quella petrarchesca. Selezionare una voce dal thesaurus:
* assente (non c'è divisione in parti)
* petrarchesca (la divisione in parti cade tra Rvf 263 e 264)
* non petrarchesca (la divisione in parti è presente ma non cade tra Rvf 263 e 264)

La compilazione del campo è obbligatoria.

### Ranges

Permette di registrare la sequenza dei componimenti quale è presentata dal testimone.

> La compilazione del campo deve osservare la seguente sintassi:
> * -i componimenti di Rvf sono rappresentati dal numero d’ordine secondo la redazione definitiva; 
> * -una sequenza di componimenti di Rvf può essere espressa attraverso i suoi estremi separati da trattino orizzontale (“-”); 
> * -eventuali Disperse sono indicate dal numero d’ordine secondo la silloge di Solerti seguito da “d”; 
> * -testi dei Rvf trasmessi in redazioni precedenti a quella definitiva sono indicati dal loro numero d’ordine nei Rvf seguito da “a”; 
> * -ogni elemento o intervallo di elementi è separato da spazio. 

[INSERIRE ESEMPIO SCREENSHOT]

Una volta inserita la sequenza dei componimenti, cliccare il tasto _add_ [ICONA] alla destra del campo.  
Al di sotto del campo comparirà l'elenco dei componimenti inseriti.  

[INSERIRE STESSO ESEMPIO SCREENSHOT]

Una volta inserita la sequenza, è possibile eventualmente aggiungere altri componimenti o intervalli di componimenti attraverso il campo _ranges_. Tali componimenti saranno aggiunti in coda alla sequenza già inserita.

Dall'elenco dei componimenti inseriti è possibile, attraverso l' [[editor|Editor_Brick]], eliminare singoli componimenti o intervalli mediante il tasto _delete_ [ICONA], oppure modificarne l'ordine relativo mediante i tasti _move up_/_move down_ [ICONE].

Qualora lo si ritenga preferibile, è possibile procedere inserendo i componimenti e gli intervalli uno per volta nel campo _ranges_, ripetendo ogni volta l'operazione di aggiunta mediante il tasto _add_ [ICONA].

Il tasto _delete all ranges_ [ICONA] permette di eliminare l'intera sequenza inserita.

La compilazione del campo è obbligatoria.
  
## Layout 🚧 
Permette di indicare la tipologia di impaginazione dei componimenti.

Nella sezione vengono visualizzate celle numerate corrispondenti a ciascun componimento, secondo la selezione e l'ordine indicati precedentemente.

Il campo **layout** permette di indicare attraverso un 🌵 thesaurus gerarchico 🌵 il tipo di impaginazione dei componimenti:

🌵 
* \---
* 1 colonna
* 2 colonne
  * verticale
  * orizzontale
    * intercolumnio fisso
    * intercolumnio mobile
* prosa
🌵 

Per attribuire una tipologia di impaginazione, occorre selezionare i relativi componimenti.  
!!!COME SELEZIONARE
Attraverso il tasto _select all_ [ICONA] è possibile selezionare tutti i componimenti. 

Occorre dunque selezionare i componimenti e attribuire loro un layout.  
Alternativamente, possono essere selzionati manualmente. La seleziona manuale avviene in tre modi:
* con click seleziona solo il poem cliccato;
* con shift + click se non c'e' nulla di selezionato come sopra; altrimenti aggiunge alla selezione un range dal piu' vicino a quello cliccato, privilegiando quelli a dx del click;
* con ctrl + click seleziona in aggiunta all'esistente.
I componimenti possono essere selezionati automaticamente per genere metrico utilizzando il campo **presets** che funziona come filtro.  

Nella casella di ogni componimento è inoltre possibile aggiungere un nota premendo il tasto edit.

!!!COME APPLICARE

!!!RICORDARSI DI DESELEZIONARE PER NUOVA APPLICAZIONE

!!!COME CANCELLARE (TUTTO): selezionare (tutto) e "---"

La compilazione del campo è obbligatoria???

## Note

Il campo **note**, che consiste in una stringa di testo libero, può essere utilizzato per fornire informazioni aggiuntive rispetto ai dati inseriti nella parte, 🚧 ad es. per l’inserimento di materiale non petrarchesco o di poesie di corrispondenti all’interno della sequenza di testi dei Rvf; la segnalazione di trascrizioni interrotte; l’eventuale dipendenza dell’ordine attuale dei componimenti da guasti materiali del codice, etc.


La compilazione del campo è facoltativa.

## Save ⚠️ 

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
