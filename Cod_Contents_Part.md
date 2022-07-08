# Cod Contents Part
_Cod Contents Part_ permette di fornire la descrizione interna, elencando le opere nella successione attestata dal manoscritto. 

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-codicology#codcontentspart]].

Per aggiungere la parte, selezionare **_contents_** dal menu a tendina, quindi cliccare su **_add part_**. 

## Content 
Per ogni opera è creato un elemento _content_ mediante un [[editor|Editor_Brick]].

L'elemento _content_ è utilizzato anche per indicare le carte bianche presenti nel manoscritto. In questo caso nell'elemento sono compilati solo i campi obbligatori _range_, con l'indicazione della carta, e il campo _title_, con la voce 🚧 "blank" / "-".

🚧  Il contenuto di ampie miscellanee, in cui non è possibile una chiara individuazione interna delle opere, è indicato da un titolo generale (nel campo _title_), ad es. "antologia poetica", "miscellanea religiosa". Ove sia possibile specificare determinate partizioni (es. sezioni d'autore in miscellanee poetiche), è possibile indicarle nella sezione _Annotations_.

### Eid
Permette di attribuire o richiamare l'identificativo dell'opera, secondo le linee guida definite per gli [[identificativi|EID_brick]].

La compilazione del campo è obbligatoria nel caso in cui l'opera corrisponda a un _Item Text_. È facoltativa negli altri casi.

### Range
Permette di indicare l'intervallo di carte che trasmette il testimone secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]]. È possibile inserire intervalli discontinui.

La compilazione del campo è obbligatoria.

### Tag
Permette di inserire un'etichetta utile ai fini della ricerca.

La compilazione del campo è facoltativa.

### Author Id 🚧 
Permette di inserire il nome dell'autore dell'opera testimoniata.

I nomi d’autore del testo sono espressi in forma normalizzata. I nomi degli autori fino al sec. XII sono dati in italiano e in forma breve (Cicerone e non M. Tullio Cicerone); si specifica ulteriormente solo per possibili omonimi (Lattanzio Placido vs. Lattanzio Firmiano); dopo il sec. XII i nomi degli autori sono dati in lingua originale normalizzata; inoltre, il nome dell’autore non deve essere mai accompagnato dalla qualifica di ‘santo’ (Agostino e non Sant’Agostino) e nei casi di omonimia la distinzione è data dalla provenienza (Agostino di Canterbury). 

⚠️ Nel caso in cui l'opera corrisponda a un _Item Text_ o sia registrata nella _Person Works Part_ di un _Item Person_, il campo è lasciato vuoto.

La compilazione del campo è facoltativa.

### Claimed Author
Permette di inserire l'indicazione d'autore quale è fornita dal testimone, nel caso diverga dall'attribuzione accettata. Il nome è espresso in forma normalizzata.

La compilazione del campo è facoltativa.

### Title
Permette di inserire il titolo dell'opera.

I titoli sono dati nella lingua del testo: dunque, in latino se il testo è in latino (anche in caso di traduzioni), in italiano o altro volgare se il testo è in italiano o altro volgare (anche in caso di traduzioni). I titoli in volgare si danno sempre senza articolo. Nel caso di opere non identificate, trascrivere il titolo presente nel ms. o, se assente, elaborare un titolo e segnalarlo tra parentesi quadre, es. “[Raccolta di testi astrologici]”.

La compilazione del campo è obbligatoria.

### Claimed Title
Permette di inserire l'indicazione del titolo dell'opera secondo quanto espresso nella rubrica introduttiva del manoscritto.

La compilazione del campo è facoltativa.

### Location
Permette di precisare la porzione dell'opera trasmessa dal testimone, qualora essa sia suddivisa in partizioni riconoscibili (ad es. il VI canto dell'Eneide; il primo trattato del Convivio).

La compilazione del campo è facoltativa.

### Note
Permette di inserire informazioni che non è possibile esprimere nel modello, come ad es. note filologiche relative al testimone, informazioni sulla patina linguistica, informazioni cronologiche, etc.

La compilazione del campo è facoltativa.

### Incipit
Permette di registrare l'incipit dell'opera quale è espresso nel testimone, in forma diplomatica, seguito da tre punti sospensivi.

La compilazione del campo è facoltativa.

### Explicit
Permette di registrare l'explicit dell'opera quale è espresso nel testimone, in forma diplomatica, preceduto da tre punti sospensivi.

La compilazione del campo è facoltativa.

### States
Permette di indicare la presenza di eventuali anomalie del testimone dipendenti da cause meccaniche, da difetti della tradizione o da scelte del copista. Il thesaurus permette di selezionare tra:
* _acefalo_: testo privo dell’inizio;
* _mutilo_: testo privo della fine;
* _lacunoso_: testo con mancanze interne dovute a perdita di carte;
* _interrotto_: testo la cui trascrizione è rimasta in sospeso;
* _incompleto_: testo senza interruzioni con mancanze non imputabili a perdita di carte;
* _estratti_: sezioni di un testo accorpate e trascritte con intento antologico o come citazioni.

La compilazione del campo è facoltativa.

### Annotation
Permette di indicare, descrivere e trascrivere particolari eventuali partizioni testuali o paratestuali significative attestate dal testimone. Può essere utilizzato per registrare prefazioni, argomenti, rubriche, testi di dedica, o ulteriori partizioni testuali significative: ad esempio, se il contenuto descritto consiste in una silloge di poesie di uno o di più autori, è possibile indicare in questa sezione le suddivisioni ad essa pertinenti.

⚠️ Per i Rvf si segnalano in questa sede: la presenza di eventuali indici o tavole dei contenuti (se non presenti nel progetto iniziale saranno menzionati nella sezione History).

Per ogni partizione testuale è creato un elemento _annotation_ mediante un [[editor|Editor_Brick]].

La compilazione della sezione è facoltativa. 

La sezione prevede i seguenti campi, tutti obbligatori:
* _type_: la tipologia dell'elemento, selezionando tra:
   * _rubrica_;
   * _prefazione_;
   * _dedica_;
   * _capitolo_;
   * _altro_.
* _range_: l'intervallo di carte che trasmette l'elemento secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]]. È possibile inserire intervalli discontinui.
* _incipit_;
* _explicit_;
* _text_: la trascrizione integrale o dei passi significativi dell'elemento.

⚠️ Per ogni elemento _annotation_ inserito è necessario salvare cliccando sul tasto di spunta blu.


## Save ⚠️ 

Per ogni elemento _content_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.

