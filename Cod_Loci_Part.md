# Loci Part [loci]
**Loci Part** permette di registrare la lezione dei loci critici relativi alla tradizione dei Rerum vulgarium fragmenta. 
Per ogni luogo critico sono registrati:
* l'indicazione del numero d'ordine del componimento e il numero di verso;
* l'indicazione della collocazione sul codice (carta e linea);
* la trascrizione integrale della lezione;
* una riproduzione della carta corrispondente.

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-itinera#codlocipart]].

***   
Per aggiungere la **Loci Part**, selezionare **loci** dal menu a tendina della scheda di riepilogo dell'item, quindi cliccare sul tasto **add part**.

Per aggiungere un **Locus**, una volta creata la parte, cliccare su **add Locus**.
***  

## Locus

### Citation
Campo **obbligatorio**.

Il campo **citation** permette di fornire l'indicazione topografica del locus che si intende registrare.  
L'indicazione è costituita dal numero d’ordine delcomponimento seguito dal numero di verso, separati, senza spaziatura, da un punto. Un thesaurus permette la selezione tra una lista predefinita di loci critici.

Si presenta di seguito l'elenco dei loci, affiancati dalla lezione critica (secondo il testo 🚧 Contini):

* 53.86: Fortuna ingiurïosa non contrasti
* 53.106: ti chier mercé da tutti sette i colli
* 70.10 Drez et rayson es qu’ieu ciant e· m demori
* 80.3: scevro da morte con un picciol legno
* 81.5: Ben venne a dilivrarmi un grande amico
* 85.13: Et se non ch’al desio cresce la speme
* 102.6: vide farsi Fortuna sì molesta
* 102.8: per isfogare il suo acerbo despitto
* 132.14: e tremo a mezza state, ardendo il verno
* 148.10: d’Amore, ove conven ch’armato viva
* 274.3: mi fanno guerra intorno e ’n su le porte
* 289.4: è ritornata, et a la par sua stella
* 312.12: Noia m’è ’l viver sì gravosa et lunga
* 359.33 et che sùbito al ciel volasti poi
* 359.66 salvando inseme tua salute et mia
* 360.7: di paura et d’orrore
* 360.8: quasi huom che teme morte et ragion chiede
* 360.19: per servir questo lusinghier crudele
* 360.46: Cercar m’à fatto deserti paesi
* 361.12: di lei ch’è or dal suo bel nodo sciolta 
* 361.13: ma ne’ suoi giorni al mondo fu sì sola
* 362.6: udendo lei per ch’io mi discoloro
* 363.4: spenti son i miei lauri, or querce et olmi
* 363.7: i miei penser’, né chi li agghiacci et scaldi


### Range
Campo **obbligatorio**.

Il campo **range** permette di indicare la collocazione del locus nel codice secondo il modello [[CodLocationRange|Cod_LocationRange_Brick]].  
Occorre indicare carta, facciata, colonna (ove pertinente), riga corrispondenti al luogo critico.


### Text
Campo **obbligatorio**.

Il campo **text** permette di inserire la lezione del manoscritto relativa al luogo critico.

<sub>
Aggiungere esclusivamente i loci critici che presentano lezioni divergenti in modo sostanziale dal testo base (si escludono dunque i casi di variabilità ortografica). Nel campo text si riporta la lezione del testimone in trascrizione interpretativa, secondo i seguenti criteri:  

-divisione delle parole;  

-introduzione di segni diacritici (accenti, apostrofi) secondo l’uso moderno;   

-scioglimento delle abbreviazioni senza ricorso alle parentesi tonde;  

-maiuscole e minuscole secondo l’uso moderno (per quanto riguarda le entità personificate, ad es. 102.6: Fortuna, e le maiuscole ad inizio verso, ad es. 53.86, 70.10, etc., ci si attiene all’uso del testo base); [o trascrivere tutto minuscolo, per semplificare?]

-distinzione tra u e v secondo l’uso moderno;

-unica forma breve di -i;

-mantenimento delle particolarità grafiche del testimone (es. h etimologiche, nessi -ct-, -pt-, grafie -ngn-, -lgl-, -ch-, x, ç, etc.); [compromette forse l’interrogabilità, ma normalizzare in questi casi è rischioso; bisogna capire come funzionerà il motore di ricerca]

-l’eventuale presenza di punteggiatura o di segni diacritici nel testimone non è riportata.

Rappresentano casi particolari: [tutte le soluzioni di seguito potrebbero compromettere l’interrogabilità (e sollecitare l’arbitrio dei compilatori); occorre capire come è meglio comportarsi, anche in base al funzionamento del motore di ricerca]

-se il componimento relativo a un locus è assente nel testimone, il locus non viene registrato; se invece il testo è presente ma il verso corrispondente al locus è assente, il locus è registrato e nel campo text si inserisce la dicitura “[vacat]”; 

-in presenza di guasti materiali che compromettano la leggibilità del verso o di parte del verso corrispondente al locus, nel campo text la parte illeggibile si indica con […]; se è possibile integrare le lettere mancanti per congettura si indichino tra parentesi quadre; [forse si rischia di sollecitare l’arbitrio dei compilatori, ma nel caso di integrazioni ovvie potrebbe essere meglio dare la lezione ricostruita]

-in presenza di interventi correttori del copista come rasure, cancellature, lettere soprascritte, nel campo text si trascrive la lezione risultante dall’intervento e di seguito, tra parentesi quadre, la lezione precedente e la natura dell’intervento, ad esempio: “Fortuna ingiuriosa non contrasti [‘Furtuna’ con ‘o’ spscr. ???]”.

-in presenza di postille che trasmettono varianti rispetto alla lezione presente a testo, nel campo text si trascrive la lezione a testo e di seguito, tra parentesi quadre, la variante, la posizione, la tipologia di richiamo, la mano responsabile, in questo modo: lezione testimone [‘variante’, posizione, richiamo, mano], ad esempio: “facti son i miei lauri or querce et olmi [‘spenti’, in margine, con segno di richiamo e introdotto da ‘al(iter)’, di mano sec. XVI (mano b)]”.

-le lezioni in cui sono presenti realizzazioni agrammaticali sono trascritte in forma diplomatica; in particolare, le lezioni relative al locus 70.10 vanno sempre trascritte in forma diplomatica. 

</sub>

***
### Images
Per inserire un'immagine della carta del codice che trasmette il locus, cliccare su **add image**. Per la compilazione vedi [[Image|Cod_Image_Brick]].
***



Per ogni testo collegato è creato un elemento _locus_ mediante un [[editor|Editor_Brick]].



Permette di indicare i dati cronologici relativi a ___ secondo il modello [[Asserted Chronotope|Asserted_Chronotopes_Brick]]. 

La compilazione del campo è facoltativa.

## Save ⚠️ 

Per ogni elemento _locus_ inserito è necessario salvare cliccando sul tasto di spunta blu.

Cliccare sul tasto **_save_** per salvare la parte.
La parte è correttamente salvata quando in fondo allo schermo compare la notifica **_Part saved_**.  
Completato il salvataggio, cliccare sul tasto **_Close_** per tornare alla schermata di riepilogo dell'item.
