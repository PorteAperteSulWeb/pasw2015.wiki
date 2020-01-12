Guida a cura di Guido Spanti

## 1. INTRODUZIONE

### 1.1 HOMEPAGE FLESSIBILE

Una delle grandi novità introdotte in pasw 2015 è, certamente, il nuovo modello di template di pagina “Home page”. Ridisegnato completamente nella sua struttura, ci consente, a differenza di Pasw 2013, di avere una maggiore flessibilità nella presentazione dei contenuti della nostra Homepage.

Comprendere bene il funzionamento, quindi, è importante per riuscire a sfruttare a nostro vantaggio e secondo le nostre esigenze tutte le potenzialità offerte.

### 1.2 LA DIFFERENZA CON PASW 2013

Tutti gli utenti di Pasw 2013, conoscono bene la struttura principale del contenitore in homepage, suddiviso cioè in due colonne fisse, all’interno delle quali, tramite il settaggio nelle impostazioni del tema, sono inseriti automaticamente i contenuti provenienti dagli articoli e pagine.

Se da un lato questa impostazione nativa del template di pagina semplifica notevolmente il lavoro di costruzione della homepage, dall’altro, a causa delle due colonne fisse e dei contenuti preimpostati, limita drasticamente la possibilità di apportare quelle modifiche, a volte necessarie, per venire incontro alle esigenze della singola scuola e, cosa non meno importante, ai gusti e alla fantasia del webmaster. Discostarsi quindi da questo layout, anche solo per inserire un semplice banner centrale, significa, in Pasw 2013, essere costretti a intervenire sui file “php” per modificare la marcatura del codice.

Nel nuovo template “Home page” di Pasw 2015 tutto questo non è più necessario. Grazie alla sua struttura, sviluppata per “Aree Widget”, è possibile, con pochi e semplici passaggi, diversificare notevolmente il layout di pagina, senza necessariamente scrivere righe di codice.

## 2. LA STRUTTURA

### 2.1 LE TRE FASCE ORIZZONTALI

Il nuovo modello “Home page” è stato disegnato per suddividere il contenitore in tre fasce orizzontali:
* Prima Fascia (testo homepage)
* Seconda Fascia (Area Widget Homepage)
* Terza fascia (Area Widget sotto la Homepage.)

Nella figura 1, possiamo vedere un semplice schema di questa struttura. Osserviamo i tre rettangoli rossi che delimitano le tre fasce all’interno del contenitore. La seconda e terza fascia sono rispettivamente suddivise in tre colonne, ciascuna rappresenta un’area widget.

![immagine1-schema del contenitore](http://s13.postimg.org/htjumz81j/figura1.jpg)

### 2.2 PRIMA FASCIA

Questo spazio è gestito direttamente dalla pagina Home e funziona come una normale pagina di WordPress. È possibile quindi inserire qualsiasi tipo di contenuto, come testo, immagini, video, shortcode.

L’accesso avviene attraverso la normale apertura della pagina Home, (Bacheca>Pagine>Tutte le Pagine>Home) oppure attraverso il nuovo pannello di amministrazione (Bacheca>Pasw 2015>Impostazioni>Homepage> Modifica 1° Fascia).

![immagine2-accesso alla prima fascia](http://s30.postimg.org/owpiosi6p/figura2.jpg)

La prima fascia è composta di una sola colonna, il suo contenuto si estende per tutta la larghezza del contenitore, consentendoci di avere uno spazio dedicato, staccato dagli altri contenuti, utilizzabile per informazioni di primo piano.

Il vantaggio, rispetto alla versione precedente, è notevole. Grazie alla possibilità di editare il contenuto dall’editor della pagina home e senza avere alcuna impostazione predefinita dei contenuti, le possibilità di variazioni e personalizzazioni diventano in pratica infinite.

Curiosando in qualche sito di amici della comunità che già utilizzano il nuovo tema, possiamo osservare come concretamente questo concetto sia stato realizzato.

Gli esempi sotto riportati sono due, scelti fra tanti solo per evidenziare le differenze e le possibilità di utilizzazione.

Andrea Smith nel suo sito di prova, utilizza la “prima fascia” per dare il benvenuto ai visitatori, inserisce una foto allineata a sinistra, una breve descrizione dell’Istituto scolastico e in basso, un link che invita a leggere il contenuto completo della pagina. Il tutto racchiuso in una cornice dal colore abbinato al tema.

![immagine3-esempio sito di prova Andrea Smith](http://s27.postimg.org/3s7jgju8z/figura3.jpg)

[vedi il sito di Andrea Smith](http://smitterson.altervista.org/wordpress/)

Completamente differente invece, la scelta di Giorgio Galli nel sito della sua scuola.

La prima fascia è stata utilizzata per inserire tramite shortcode, uno slideshow composto di tre slide che scorrendo in sequenza, visualizza una serie d’informazioni in evidenza alle quali è possibile accedere tramite il pulsante “Leggi tutto” posto in basso.

![immagine4-esempio sito di Giorgio Galli](http://s28.postimg.org/eygi7rg99/figura4.jpg)

[vedi il sito di Giorgio Galli]( http://www.ic2nova.gov.it/)

### 2.3 SECONDA E TERZA FASCIA

Queste due fasce sono identiche e svolgono le stesse funzioni. A differenza della prima, i contenuti non sono inseriti tramite l’editor della pagina ma usano invece i normali widget messi a disposizione nativamente da WordPress e, novità importante, anche alcuni widget appositamente sviluppati per Pasw 2015.

Alle due fasce si accede dalla bacheca (Aspetto>Widget) oppure tramite il nuovo pannello impostazioni di Pasw 2015 (Pasw 2015>Impostazioni>Homepage>Modifica 2°/3° Fascia.)

Come abbiamo visto nella figura 1, Ciascuna delle due fasce è suddivisa in tre distinte aree widget.

Accediamo dunque alla pagina dei widget e osserviamo dove queste nuove aree sono state collocate e conosciamone i loro nomi.

![immagine5-le nuove aree widget](http://s9.postimg.org/epq9ya2ov/figura5.jpg)

Subito di sotto le due aree destinate alle sidebar, si trovano le tre aree della seconda fascia:
* Home (SX) Area widget 1 della homepage (la colonna a sinistra)
* Home (CX) Area widget 2 della homepage (la colonna al centro)
* Home (DX) Area widget 3 della homepage (la colonna a destra)

A destra, invece, sono state collocate le tre aree della terza fascia:
* Sotto home (SX) Area widget 1 sotto la homepage (la colonna a sinistra)
* Sotto home (CX) Area widget 2 sotto la homepage (la colonna al centro)
* Sotto home (DX) Area widget 3 sotto la homepage (la colonna a destra)

Possiamo, a questo punto iniziare a fare qualche prova, inserendo in ciascuna delle sei aree widget, un widget di testo, assegnando come titolo, il nome dell’area widget. Il risultato ottenuto è mostrato in figura.

![immagine6-aree widget con semplice testo](http://s2.postimg.org/crbr7b5e1/figura6.jpg)

Osservando con attenzione il risultato, notiamo delle differenze nella terza fascia. Un diverso stile del testo e l’inserimento di un background in ogni area widget. Queste aree, in modo particolare, sono state pensate per ospitare i feed RSS o Atom e sono una vecchia conoscenza di pasw 2013.

Le aree widget della seconda e terza fascia oltre ad essere composte di tre colonne, possono essere anche trasformate, in base alle nostre esigenze, in due o in una. Il concetto è semplicissimo, basta lasciare vuota una qualsiasi delle tre aree widget per ottenere due colonne e allo stesso modo lasciare vuote due aree widget per ottenere una colonna.

Riprendendo quindi le nostre prove precedenti, se ad esempio cancelliamo il widget testo dalle aree widget “Home (DX) e “Sotto home (DX) otterremo due colonne (Figura 7).

Allo stesso modo cancellando anche i widget testo dalle aree widget “Home (CX) " e "Sotto home (CX) ", otterremo una sola colonna (Figura 8.)

![immagine7-aree widget a due colonne](http://s2.postimg.org/xknt6ktmx/figura7.jpg)

![immagine8-aree widget a una colonna](http://s18.postimg.org/95x1lpvmx/figura8.jpg)

## 3. I WIDGET DI PASW 2015

### 3.1 IL WIDGET CATEGORIE

Nella pagina dei widget di WordPress, nella zona dedicata ai widget disponibili, troviamo un nuovo widget chiamato “PASW @ Categorie”.

![immagine9-il widget categorie](http://s26.postimg.org/cdn9y08pl/figura9.jpg)

Sviluppato appositamente per Pasw 2015, questo widget consente di filtrare qualsiasi categoria presente nel nostro sito e di visualizzarne il risultato in una o più aree widget disponibili. Per questo tipo di contenuti, si preferisce, in genere, utilizzare la seconda fascia.

Proviamo a inserire, per esempio, “PASW@Categorie” nell’area widget “Home (SX) ”, ci sarà chiesto di compilare alcuni campi necessari per il suo corretto funzionamento.

**Titolo**: Il titolo del widget (es. “Ultime News”)

**Numero post visualizzati**: Quanti articoli visualizzare in colonna (es. “3”.)

**Categoria**: Selezionare dalla lista la categoria da visualizzare (es. “News”.)

**Mostra anteprima testuale**: spuntare se si desidera visualizzare il riassunto altrimenti saranno visualizzati solo data e titolo dell’articolo.

**Mostra immagine in evidenza**: Spuntare se si desidera visualizzare l’immagine in evidenza associata al singolo articolo. (Maggiori informazioni al capitolo 4)

**Allinea testo centralmente**: Spuntare se si desidera avere il testo centrale altrimenti sarà allineato a sinistra.

**Importante**: Nel caso in cui sia stata eseguita la migrazione da Pasw 2013, nella lista del campo “**Categoria**” saranno presenti tutte le categorie ereditate dalla versione precedente. Per un nuovo sito invece, prima di poter utilizzare il widget “**PASW@Categorie**”, è necessario aver prodotto degli articoli associati a categorie.

Dopo aver compilato tutti i campi necessari, fare clic su “Salva” per salvare le impostazioni.

![immagine10-il widget pasw@categorie nell'area widget Home(Sx)](http://s26.postimg.org/rnrqixtll/figura10.jpg)

Di seguito, il risultato ottenuto con le impostazioni in Figura 10.

![immagine11-esempio risultato](http://s26.postimg.org/50chcse1l/figura11.jpg)

Il widget PASW@Categorie può essere inserito e incolonnato all’interno delle aree widget più volte secondo le categorie da filtrare.

### 3.2 ALCUNI ESEMPI

Anche per i widget nella seconda e terza fascia, curiosiamo attraverso i siti Pasw 2015 della comunità per vedere come i nostri amici le utilizzano.

**Candida Zappacosta** ha preferito per la sua seconda fascia, una visualizzazione a tre colonne. In ciascuna, ha inserito un widget **PASW@Categorie** con il campo **categoria** settato rispettivamente a “In Evidenza”, “News”, “Circolari”. Il numero post da visualizzare è impostato a 10, le altre opzioni non sono state spuntate, in modo da visualizzare, per ciascun articolo, solamente la data e il titolo.

Per la terza fascia utilizza tre colonne, inserendo per ciascuna, il widget nativo di WordPess “RSS”. In questo modo nella sua homepage saranno visualizzati automaticamente i Feed rilasciati da “Orizzonte Scuola”, “Educazione &Scuola”, “La Repubblica Scuola”.

![immagine12-esempio Candida Zappacosta](http://s26.postimg.org/xr9b2ujvd/figura12.jpg)

[vedi il sito di Candida Zappacosta](http://comprensivo3chieti.gov.it/)

**Andrea Smith**, nel suo sito prova, utilizza una soluzione completamente diversa e interessante. Con uno sguardo nostalgico a Pasw 2013, ci aiuta a capire meglio le potenzialità dell’introduzione delle **aree widget**. Infatti, per la seconda fascia, utilizza due colonne, diversificandole completamente nei contenuti.

Nell’area widget “**Home (SX)**” sfrutta pienamente le proprietà del widget “Testo” di WordPess che consente di inserire tag HTML. Ne possiamo individuare ben tre incolonnati, ciascuno con stili, formattazione e immagini diverse.

Per l’area widget di destra, utilizza invece due widget “**PASW@Categoria**” che visualizzano rispettivamente, le categorie “News” e “Notizie Genitori Studenti”. Per ciascuno, Il numero dei post è  impostato a 4, il campo “**Mostra anteprima testuale**” è stato spuntato per far visualizzare il breve riassunto.

La terza fascia utilizza il widget “RSS” inserito in ciascuna delle aree widget.

![immagine13-esempio Andrea Smith](http://s26.postimg.org/5i7msn3mh/figura13.jpg)

[vedi il sito di Andrea Smith](http://smitterson.altervista.org/wordpress/)

### 3.3 I WIDGET DEI PLUGIN

Se nel nostro tema attiviamo alcuni plugin indispensabili per il sito scolastico, come ad esempio, quelli realizzati da **Marco Milesi** e **Ignazio Scimone**, noteremo che tra i widget disponibili, oltre al già citato **PASW@Categorie** se ne aggiungeranno altri, anche in questo caso, appositamente sviluppati per essere utilizzati nelle **aree widget**.

Possiamo individuarne qualcuno nella Figura 14.

![immagine14-i widget dei plugin](http://s26.postimg.org/a5doueqzd/figura14.jpg)

Il funzionamento è molto intuitivo e del tutto simile a **PASW@Categorie**. Una volta inseriti nelle aree widget, bisogna compilare i campi e salvare.

Possiamo vederne alcuni in azione nella homepage del sito di **Giorgio Galli**, Figura 15.

![immagine15-Esempio Giorgio Galli](http://s26.postimg.org/6zt3478d5/figura15.jpg)

[Vedi il sito di Giorgio Galli](http://www.ic2nova.gov.it/)

## 4. IMMAGINI IN EVIDENZA

### 4.1 A COSA SERVONO

Altra novità introdotta con la nuova versione del tema, è l’attivazione della funzione di WordPress ”Immagine in evidenza”. La sua utilizzazione, ci consente di associare a un articolo una specifica immagine che sarà
richiamata ogni qualvolta, si visualizza l’articolo stesso.

### 4.2 UTILIZZO

* Aprire l’articolo al quale si vuole associare l’immagine.
* Scorrere verso il basso per individuare sulla destra il Mega box “Immagine in evidenza”.
* Fare clic su “Imposta l’immagine in evidenza”.
* Caricare o selezionare dalla libreria un’immagine e fare clic sul pulsante “Imposta l’immagine in evidenza”.
* Aggiornare l’articolo.

È possibile vedere un esempio del risultato riferito al widget PASW@Categorie in Figura 11.

## 5. CONCLUSIONI

In questo Tutorial sono state prese in esame le novità introdotte nella Homepage di Pasw 2015, focalizzando l’attenzione, in modo particolare, sul contenitore (lo spazio dei contenuti in mezzo le due sidebar SX e DX). Volutamente, quindi, si è evitato di approfondire altri elementi quali, la testata, il footer, le sidebar. Questi elementi fanno parte della struttura generale del tema e forse è meglio approfondirli in un prossimo tutorial.

## 6. Videotutorial, dal canale pasw di Youtube
* [pasw2015 home page](http://www.youtube.com/watch?v=7eFYR6qiYfU), a cura di Alberto Ardizzone