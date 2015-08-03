Guida a cura di Riccardo Boccaccio

Sono disponibili alcuni videotutorial [a fine pagina](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Installazione-da-zero#video-tutorial-dal-canale-pasw-di-youtube)

# Pasw 2015: Installazione da zero con file xml
Installazione da zero del sito su modello della comunità di pratica Porteapertesulweb, CMS Wordpress, tema pasw2015 versione 1.4 di Marco Milesi con contenuti gentilmente concessi in formato xml da Renata Durighello e importati nel sito tramite plugin _WordPress Importer_

## Prerequisiti
* Spazio web, database Mysql disponibile e software per il trasferimento dei file via ftp (consiglio FileZilla)

### Installare wordpress
* Scaricare (https://it.wordpress.org/wordpress-4.2.3-it_IT.zip) e inserire via ftp Wordpress 4.2.3-it_IT nel proprio spazio web
* Scaricare il nuovo tema pasw2015 
([https://github.com/PorteAperteSulWeb/pasw2015](https://github.com/PorteAperteSulWeb/pasw2015)), decomprimerlo, rinominare la cartella da pasw2015-master a pasw2015 e inserirla via ftp nella cartella wp-content\themes di wordpress
* Creare o scegliere un database Mysql da associare al nuovo sito (occorre averne disponibile uno vuoto)
* Avviare l'installazione di wordpress digitando l’indirizzo internet nel browser dove è stato caricato wordpress (es. http://miosito.gov.it/wordpress). Quello che serve è il **Nome del database**, il **Nome utente del database**, la **Password del database**, **l'Host del database** (normalmente un numero intervallato da punti) e il **Prefisso tabelle**.
Completare l'installazione inserendo i dati richiesti.

**Nota bene**: Per una maggiore sicurezza si suggerisce di NON utilizzare come nome utente dell'amministratore, "admin" e di modificare il prefisso delle tabelle di default (wp_) con uno più complicato e meno comune.

### Caricare e attivare il tema pasw2015
* Effettuare il login
* Attivare il tema pasw2015: Aspetto—>Temi, individuare il tema pasw2015 e cliccare sul pulsante Attiva

### Attivare i moduli di pasw2015
* Pasw 2015—>Moduli, cliccare Attiva in “Tassonomia destinatari”

### Installare il plugin per il caricamento delle pagine xml
* Plugin—>Aggiungi nuovo e in “Cerca plugin” scrivere “WordPress Importer”. Invio     con la tastiera e successivamente cliccare su WordPress Importer ed infine sul pulsante “Installa adesso”. Nella schermata successiva, cliccare “Attiva plugin”.

### Caricare il file xml
1. Scaricare il file [modello-sito.2014-11-07.xml](https://drive.google.com/file/d/0ByESxbG5PXgWc0Ewa2RPank4azA/view?usp=sharing)
2. Strumenti—>Importa, cliccare su WordPress. Scegliere Sfoglia e caricare il **file xml** scaricato al punto 1.

### Sistemazione dei menu e dei widget
* Aspetto—>Personalizza, cliccare su “Navigazione” e associare i tre menù:
* Menù superiore al “Menu superiore”
* Menù principale al “Menu orizzontale”
* Menù inferiore al “Menù footer”
* Cliccare su Pagina iniziale statica e scegliere come Pagina iniziale Home
* Cliccare su Widget > Barra laterale (SX), cliccare su ciascun Widget presente e cancellarlo
* Barra laterale (DX), cliccare su Aggiungi un Widget, scegliere Menu personalizzato e selezionare il menu “Link utili”
* Cliccare “Salva e pubblica”

### Creare i Menu
* Aspetto—>Menu, cliccare su “crea un nuovo menu”, assegnargli il nome “L’istituto” e cliccare su Creazione nuovo menu. Sulla sinistra scegliere le pagine flaggando Dirigente scolastico, Organigramma, Organi collegiali, Strutture, Regolamento d'Istituto e Calendario scolastico e poi inserirle tramite il pulsante Aggiungi al menu. Cliccare su Salva menu.
* Aspetto—>Menu, cliccare su “crea un nuovo menu”, assegnargli il nome “Segreteria” e cliccare su Creazione nuovo menu. Sulla sinistra scegliere le pagine flaggando Orari apertura segreteria, Iscrizioni, Modulistica, Calendario riunioni, Pagamenti e poi inserirle tramite il pulsante Aggiungi al menu. Cliccare su Salva menu.
* Aspetto—>Menu, cliccare su “crea un nuovo menu”, assegnargli il nome “Didattica” e cliccare su Creazione nuovo menu. Sulla sinistra scegliere le pagine flaggando POF, Orari della scuola, Libri di testo, Attività e progetti e poi inserirle tramite il pulsante Aggiungi al menu. Cliccare su     Salva menu.
* Aspetto—>Menu, cliccare su “crea un nuovo menu”, assegnargli il nome “Amministrazione digitale” e cliccare su Creazione nuovo menu. Sulla sinistra scegliere le pagine flaggando Amministrazione Trasparente, Albo-Pubblicità legale, Note Legali, URP, Privacy, Elenco siti tematici e poi inserirle tramite il pulsante Aggiungi al menu. Cliccare su Salva menu.

### Associare i menu creati ai Widget
* Aspetto—>Widget, cliccare su “Menu personalizzato”, selezionare Barra laterale (SX) e poi su Aggiungi un Widget. Selezionare  il Menu “L'istituto” scrivendo come titolo lo stesso del menu e cliccare su Salva.
* Aspetto—>Widget, cliccare su “Menu personalizzato”, selezionare Barra laterale (SX) e poi su Aggiungi un Widget. Selezionare il Menu “Segreteria” scrivendo come titolo lo stesso del menu e cliccare su Salva.
* Aspetto—>Widget, cliccare su “Menu personalizzato”, selezionare Barra laterale (SX) e poi su Aggiungi un Widget. Selezionare il Menu “Didattica” scrivendo come titolo lo stesso del menu e cliccare su Salva.
* Aspetto—>Widget, cliccare su “Menu personalizzato”, selezionare Barra laterale (DX) e poi su Aggiungi un Widget. Selezionare il Menu “Amministrazione digitale” scrivendo come titolo lo stesso del menu e cliccare su Salva.

### Impostazioni del sito
* In Pasw2015-->Impostazioni inserire e impostare i campi Generali, Google Analytics, Header, Footer inserendo le informazioni desiderate.

### Cancellazione pagina di esempio del sito wordpress
* Pagine-->Tutte le pagine, cercare la “Pagina di esempio.” e cliccare su cestina.

### Cancellazione articolo di esempio del sito wordpress
* Articoli-->Tutte gli articoli cercare “Ciao mondo!” e cliccare su cestina.

### Attivazione opzione “Riassunto”
* In Impostazioni—>Lettura scegliere Riassunto in corrispondenza di “Per ciascun articolo in un feed, mostra” e Salvare le modifiche.

### Personalizzazione dei permalink
* Impostazioni—>Permalink e in Impostazioni comuni scegliere Nome articolo e successivamente cliccare su Salva le modifiche

Il tema è predisposto per l’utilizzo del plugin [Breadcrumb NavXT](https://wordpress.org/plugins/breadcrumb-navxt/) per le briciole di pane.
Inoltre tra i plugin “essenziali” per la gestione dei contenuti obbligatori per i siti delle PA, si consigliano:

di Ignazio Scimone
* [Albo Pretorio On Line](https://wordpress.org/plugins/albo-pretorio-on-line/)

di Marco Milesi
* [Amministrazione Trasparente](https://wordpress.org/plugins/amministrazione-trasparente/)
* [AVCP XML Bandi di gara](https://wordpress.org/plugins/avcp/)      

altre soluzioni degli stessi
* [http://wpgov.it/](http://wpgov.it/)
* [http://plugin.sisviluppo.info/](http://plugin.sisviluppo.info/)

##Video tutorial, dal canale pasw di Youtube
* [Installazione da zero](//www.youtube.com/watch?v=8aWtkf3zd-Q), a cura di Alberto Ardizzone
* [Da Pasw2013 a Pasw2015](//www.youtube.com/watch?v=NdrT_yjaCXQ), a cura di Alberto Ardizzone