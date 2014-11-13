A cura di Guido Spanti
(il tutorial è stato pubblicato nel gruppo facebook "siti scolastici")
##Modulo per creare e gestire barre laterali personalizzate
###1 INTRODUZIONE
####1.1 GESTIONE DEI MODULI
Con il rilascio della versione 1.0 di Pasw2015, sono state introdotte tante novità, tra queste, oltre al rinnovato e pratico pannello di amministrazione, troviamo la “Gestione dei Moduli”. Questa funzionalità consente agli utenti di avere a disposizione alcuni strumenti opzionali di utility (moduli) che possono essere attivati a scelta tra quelli disponibili. Il loro utilizzo quindi, è inteso come funzionalità aggiuntive, che possono essere d’aiuto durante il lavoro di costruzione del sito.
Il tema, infatti, nella sua configurazione nativa, mette già a disposizione tutti gli strumenti necessari per l’implementazione del sito scolastico, anche senza dover necessariamente attivare i moduli.
####1.2 ATTIVAZIONE MODULI
I moduli, al momento dell’installazione del tema Pasw 2015, sono disattivati per impostazione predefinita. Per poterli attivare bisogna accedere alla gestione moduli dalla bacheca, tramite il menu Pasw 2015 => Moduli.

![immagine1-moduli](http://s27.postimg.org/rwgbfr6nn/sidebar_01.jpg)

Selezionare la voce di menu “Moduli” per aprire la finestra “Funzioni aggiuntive integrate”.
Individuare il modulo che s’intende utilizzare e fare clic su ”Attiva”.
![immagine2-finestra funzioni aggiuntive](http://s13.postimg.org/s6mx20won/sidebar_02.jpg)
###2 IL MODULO SIDEBARS GENERATOR
####2.1 A COSA SERVE E QUANDO È UTILE UTILIZZARLO
Il modulo Sidebar Generator consente di creare e gestire più barre laterali personalizzate e associarle alle singole pagine.
Chi migra da pasw2013 conoscerà di sicuro l’ottimo plugin “Widget Logic” che consente, tramite l’inserimento dei tag condizionali di WP, di visualizzare i vari widget in pagine diverse. Nel caso in cui però ci si ritrovi ad avere una quantità considerevole di widget nella stessa Sidebar, nel nostro caso “Barra laterale (DX) ”, la gestione risulta confusa e difficile da mantenere. L’esempio più esplicativo è quello di voler avere una rightsidebar nell’home completamente diversa da quella delle altre pagine, oppure, averne una differente per ogni pagina utente. Sidebars Generator viene incontro a questa esigenza consentendoci di creare, con estrema semplicità, delle nostre sidebar dove poter inserire tutti widget necessari a una
personalizzazione delle pagine ordinata e funzionale.
####2.2 COME FUNZIONA
1. Attivare il modulo “Sidebars Generator”, seguendo le istruzioni riportate al punto 1.2.
2. Notare che in bacheca, è stata aggiunta una nuova voce al menu principale di Pasw 2015 con il nome di “Sidebar”.
![immagine3-menu sidebar](http://s8.postimg.org/3jr5fjbr9/sidebar_03.jpg)
    Fare clic su Sidebar per aprire la finestra “Barre Laterali Pasw”.
![immagine4-barre laterali pasw](http://s13.postimg.org/3wn1odugn/sidebar_04.jpg)
3. Fare clic sul pulsante “Aggiungi Nuova Sidebar”.
    Nella finestra modale inserire il nome scelto per la sidebar personalizzata, ad esempio “La mia Sidebar”, e confermare.
![immagine5-nome sidebar](http://s7.postimg.org/6f2v0jgfv/sidebar_05.jpg)
4. Accertarsi che la sidebar appena creata sia stata inserita nell’elenco delle sidebar personalizzate.
![immagine5-elenco sidebar personalizzate](http://s28.postimg.org/949tzmpzh/sidebar_06.jpg)
5. Da Aspetto => Widget, portasi nella pagina dei widget.
    Individuare la nuova sidebar “La mia Sidebar” e inserire all’interno tutti i widget che devono essere visualizzati nella pagina con sidebar personalizzata.
![immagine7-pagina widget](http://s3.postimg.org/5timax7wj/sidebar_07.jpg)
6. Per associare la nuova sidebar personalizzata a una pagina, è necessario aprirla e individuare, scorrendo in basso, un nuovo mega box chiamato “Pasw Sidebar” con all’interno un selettore preimpostato su “Barra laterale (DX)”.
    Questo Mega box è stato generato automaticamente al momento dell’attivazione del
modulo.
![immagine8-il meta box](http://s11.postimg.org/ugbje0a7n/sidebar_08.jpg)
7. Scorrere il selettore, selezionare il nome della sidebar personalizzata “La mia Sidebar” e aggiornare la pagina.
![immagine9-selettore sidebar](http://s1.postimg.org/ns8xa16kv/sidebar_09.jpg)
8. Portarsi in visualizzazione pagina per notare come la rightsidebar di default, sia stata sostituita con i contenuti della sidebar personalizzata “La mia Sidebar”.
9. Ripetere la procedura dal punto 6, se si vuole associare la stessa sidebar ad altre pagine. Ripetere invece la procedura dal punto 2 se si ha la necessità di generarne una nuova.

###3 NOTE
* Il modulo è abilitato a funzionare solamente per la rightsidebar.
* La sidebar predefinita, anche quando il modulo è attivo, è sempre “Barra laterale (DX)”.
* Anche se la lista all’interno del mega box “Pasw Sidebar” visualizza tutte le sidebar presenti nel tema, si consiglia di associare solo ed esclusivamente le sidebar personalizzate create con il generatore. È possibile in ogni caso selezionare “Barra laterale (DX)” per ripristinare l’associazione di default.
* È praticamente possibile generare un numero illimitato di sidebar, si consiglia ovviamente di non esagerare ma invece, ottimizzare.
* Anche con il modulo attivo, è possibile continuare ad utilizzare il buon “Widget Logic”.
* La funzione è abilitata solo per le pagine. Negli articoli, il mega box “Pasw Sidebar” non sarà visibile.
* A causa di una svista dovuta a una precedente versione, la nota delle informazioni nel mega box (nota: bisogna creare prima una Sidebar da Aspetto > Pasw Sidebar), va sostituita con (nota: Bisogna prima creare una Sidebar da Pasw 2015 > Sidebar).