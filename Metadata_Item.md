# Metadata 

I metadati inseriti in _**Metadata Part**_ descrivono sinteticamente l'_item_ che si intende compilare.  

La descrizione del modello è disponibile su [[Github|https://github.com/vedph/cadmus-general#metadatapart]].

I campi vanno compilati diversamente a seconda della tipologia di _item_.

<sub> 
 
**Title**: indica il nome dell'_item_.

**Description**: è una breve descrizione dell'_item_, che ne costituisce l'anteprima di visualizzazione nella schermata di riepilogo.

**Facet**: indica la tipologia dell'_item_ - _Person_, _Text_ o _Manuscript_.  

**Group ID**: raccoglie le eventuali etichette dell'_item_, che permettono di inserirlo in _sottocorpora_ di _item_ coerenti. 

**Flags**: indicano se l'item è stato completato (_completed_) o revisionato (_revised_). </sub>

  


***


## _Metadata_ dell'_Item Person_

### Title
Inserire il nome del corrispondente nella forma riportata nel **repository**.

Per gli **anonimi**, ricorrere alla formula _anonimo_ + specificazione
: anonimo (autore di)
: anonimo (citato in)



### Description

Compilare ripetendo il nome nella forma già inserita in _**title**_, aggiungendo tra parentesi tonde la data e il luogo di nascita e di morte, precedute dalle sigle **_n._** (nascita) e _**m.**_ (morte), come nell'esempio:  
<sub> Francesco Petrarca (n. Arezzo 1304 - m. Arquà 1374). </sub>   

Quando una data è approssimativa o ipotetica, alla data segue l'abbreviazione **ca.**.   

<sub> esempio </sub>  

Quando il luogo e/o la data sono incerti, l'indicazione dell'uno e/o dell'altra va accompagnata con il segno **?**.  
<sub> esempio </sub>  

Se la data e/o il luogo di nascita o di morte sono ignoti, si ricorre al segno **?**.  
<sub> esempio </sub>  

### Facet

Selezionare _**Person**_ dal menu a tendina.

### Group ID

Questa è un’etichetta che possiamo usare o non usare a seconda di cosa riteniamo più utile. L’etichetta serve a raggruppare gli item, in questo caso i corrispondenti, secondo logiche utili alla ricerca. Se per esempio riteniamo utile una divisione geografica (dico a caso) possiamo segnalare corrispondenti “italiani”, francesi e così via. I criteri devono però essere chiari e tenere conto di tutto il corpus.

Etichette:
- corrispondenti diretti di Petrarca
- copisti di opere di Petrarca


## _Metadata_ dell'_Item Text_  

### Edizioni di riferimento

Seguire queste edizioni:

F. Petrarca, _Epistulae metricae. Briefe in Versen_, herausgegeben von O. und E. Schönberger, Würzburg, 2004.  
L. Refe, _I 'fragmenta' dell'epistola Ad Posteritatem di Francesco Petrarca_, Messina, 2014.  
F. Petrarca, _Le Familiari_, ed. critica per cura di V. Rossi, 4 voll., Firenze, 1933-1942.  
F. Petrarca, _Lettere disperse. Varie e Miscellanee_, a cura di A. Pancheri, Parma, 1994.   
F. Petrarca, _Liber sine nomine_, a cura di G. Cascio, Firenze, 2015.  
F. Petrarca, _Res seniles_, a cura di S. Rizzo, con la collaborazione di M. Berté, 4 voll., Firenze, 2006-2017.   
F. Petrarca, _Contra eum qui maledixit Italie_, a cura di M. Berté, Firenze, 2005.  
F. Petrarca, _Improvvisi. Un’antica raccolta di epigrammi_, a cura di M. Berté, Roma, 2014.  
F. Petrarca, _Invectiva contra medicum. Invectiva contra quendam magni status hominem…_, a cura di F. Bausi, Firenze, 2005.      
[...]


### Title

Inserire il titolo del testo schedato.  

Per i **testi di Petrarca** si ricorre alle abbreviazioni adottate dall'Edizione Nazionale.  

Per le **lettere di Petrarca** e per i **testi dei _Rerum vulgarium fragmenta_** si ricorre all'abbreviazione del titolo della raccolta, seguita dall’indicazione del libro in cifre romane e dal numero d’ordine del testo in numeri arabi, ove presenti. 

  
Per le **lettere disperse** si fa riferimento alla numerazione dell'edizione Pancheri.   

<sub> Es. Fam. I 1 (per Familiarium rerum libri, I 1)  
Rvf 67 (per Rerum vulgarium fragmenta 67)
Epyst. III 6 (per Epystole, III 6)   
Sen. XII 1 (per Res seniles, XII 1)   
Disp. 5 (per la lettera dispersa 5, ed. Pancheri)  
SN 7 (per Sine nomine, 7)  
Ad post. (per Ad posteritatem) </sub>

Per le lettere di cui sono conosciute **redazioni precedenti**, nel titolo sarà specificata la redazione, tranne la definitiva.

<sub> Esisterà quindi una scheda per ‘Fam. VIII 1 gamma’; una per ‘Fam. VIII 1 beta’; e una ‘Fam. VIII 1’ (la redazione definitiva). </sub> 

Per le **lettere dei corrispondenti** e **dei corrispondenti di corrispondenti** si inserisce l’incipit del testo.  

Per le **lettere perdute**, il titolo coincide con:
* l'incipit, quando conosciuto;
* **lettera perduta (r. a.xxxx)** quando conosciamo la catena - risposta
* **lettera perduta (p. a xxxx)** quando conosciamo la catena - proposta
* **lettera perduta (c. in xxx)** quando non conosciamo la catena - citata


Per i **testi perduti**, ricorrere alla formula _testo perduto_ + specificazione
* **testo perduto (r. a.xxxx)** quando conosciamo la catena
* **testo perduto (p. a xxxx)** quando conosciamo la catena
* **testo perduto (c. in xxx)** quando non conosciamo la catena

Nel caso in cui di una catena a più anelli sia noto soltanto l'ultimo, si procede con lo stesso titolo aggiungendo numeri (da 1 a n) a ritroso, partendo dall'anello noto.


### Description
 
Ripetere il titolo nella forma inserita nel campo **titolo** seguito dall'intestazione, ove presente. I due elementi sono separati dalla virgola.

<sub> Es. Fam. I 1, Ad Socratem suum </sub>

### Facet

Selezionare _**Text**_ dal menu a tendina.

### Group ID

Etichette: 
testi poetici
testi in morte
lettere
redazioni gamma
redazione beta



## _Metadata_ dell'_Item Manuscript_



### Title
Inserire la segnatura del codice per esteso: Città, Biblioteca (nome ufficiale), fondo e collocazione, non preceduti dall’indicazione “ms.” o “cod.” - a meno che la sigla ms non sia prevista dalla segnatura ufficiale del codice

NB. Gli elementi sono separati da virgola. Verificare la correttezza di tutti gli elementi e la coincidenza con le segnature ufficiali delle singole biblioteche. 

es.: 
Firenze, Biblioteca Medicea Laurenziana, Pluteo 42.1
London, British Library, Harley MS 3410.


### Description
Inserire dato topico seguito da dato cronico.
es.: Firenze, 1384
Italia settentrionale, XV sec.


### Facet

Selezionare _**Manuscript**_ dal menu a tendina.

### Group ID
Etichette: 
- solo Rvf (per i mss che contengono solo ed esclusivamente Rvf)
- Rvf raccolta (per i mss. che contengono i Rvf in quanto raccolta, anche quando incompleta e anche quando accompagnata da altri testi) / Rvf singoli (per i mss che contengono singoli testi di Rvf)
 
