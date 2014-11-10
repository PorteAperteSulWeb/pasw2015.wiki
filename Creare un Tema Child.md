Questa pagina per ora consideratela come un work in progress.
Riporto l'ottimo lavoro che Caterina Toccafondi ha pubblicato nel gruppo Facebook "Siti scolastici" per la creazione del tema child.
Un grazie quindi per il prezioso contributo che per maggior fruibilità viene qui ripreso  
##Introduzione
I temi child permettono di personalizzare un tema senza dover modificare il tema
originale.
Il tema child deve contenere tutti i file che andremo a copiare dal tema originale e che
abbiamo intenzione di modificare: WordPress darà priorità di caricamento ai file del
tema child presenti, ignorando quelli del tema parent (genitore). I file che invece non
saranno stati copiati dal tema parent al tema child, verranno comunque letti da
WordPress dalla cartella del tema originario. Per chiarire meglio la questione,
immaginiamo di creare un tema child con il solo file style.css (unico file richiesto
necessariamente affichè il tema child possa esistere): attivando questo tema child,
WordPress leggerà il contenuto del file style.css dal nuovo tema appunto, ma
continuerà a leggere le altre pagine (come ad esempio 404.php o header.php ecc) dal
tema orginario.  
Se invece volessimo apportare modifiche ad altri file dobbiamo copiare nella cartella i
file che ci interessano.

##Perché utile creare un tema child?
In caso di aggiornamento del tema originario, non perderemo le modifiche fatte sul
file style.css del tema child. È consigliabile ricreare il tema child con i nuovi file
copiandoli dal tema originale aggiornato e riapplicando quindi le modifiche.
Lavorando su un tema child inoltre, in caso di errore nei file è sufficiente riattivare il
tema originario per ripristinare l’operatività del sito, non compromettendone quindi
l’efficienza.

##La cartella per il nuovo tema child.
Creare la cartella in locale e poi trasferirla via ftp dove solitamente ci sono i temi di WordPress, ossia wp-content/themes, per comodità dare un nome alla cartella che riporti al nome del tema che vogliamo utilizzare come tema genitore più il suffisso -child, quindi nel nostro caso pasw2015-child

##Il primo file del nuovo tema child.
La prima cosa da fare nella cartella del nuovo tema è la creazione del file style.css. Si
potrebbe tranquillamente fare una copia dello stesso file del tema genitore, oppure
potrebbe essere più comodo partire da un file vuoto e riportare solo la modifica.
