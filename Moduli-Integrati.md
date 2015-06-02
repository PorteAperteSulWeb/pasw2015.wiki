Pasw2015 integra alcuni moduli, disabilitati di default, per permettere una rapida espansione del sito con funzioni comuni.

Per una scelta consapevole, riportiamo una breve descrizione di ognuno, una piccola spiegazione del funzionamento e un paragone con le alternative disponibili.

### Categorie nelle Pagine
Questa funzione offre la possibilità di mostrare nelle pagine una lista degli ultimi 5 articoli prelevati da una categoria di WordPress selezionabile durante la creazione o modifica di un contenuto.

Sconsigliamo di abilitare questa funzione su installazioni nuove in quanto il CMS offre nativamente alternative migliori nella maggior parte dei casi. Nelle versioni precedenti di Pasw questa funzione sostituiva di fatto le visualizzazioni archivio in quanto gli articoli venivano mostrati in una pagina tramite questa funzione. Pasw2015 offre una visualizzazione archivio completamente rinnovata e filtrabile per una più facile ricerca e catalogazione dei contenuti.

#### Come funziona
Una volta attivato, comparirà un nuovo riquadro nel back-end durante la creazione o modifica delle pagine.

#### Alternative
Molti plugin possono svolgere questo compito in modo analogo. Tuttavia questo modulo garantisce una miglior integrazione grafica.

### Sidebars Generator
Crea e gestisci più barre laterali e associale alle pagine.

#### Come funziona
Una volta attivato comparirà una nuova pagina in "Pasw 2015 > Sidebar" in cui aggiungere nuove barre laterali. Queste stesse barre potranno poi essere associate a una pagina in fase di creazione/modifica del contenuto stesso.
Per l'inserimento degli widget valgono le procedure standard di WordPress in "Aspetto > Widget"

#### Alternative
Alcuni plugin come Display Widget o Widget Logic svolgono un compito analogo. In linea di massima, se l'esigenza è quella di utilizzare sidebar diverse in molte pagine, la funzione potrebbe fare al caso tuo.
Al contrario, se l'obbiettivo è quello di mostrare o nascondere pochi widget su gruppi di visualizzazioni (es. pagine, categorie,...), allora i 2 plugin precedenti potrebbero essere una scelta migliore.

### Tassonomia destinatari
Questa funzione genera una tassonomia personalizzata denominata “Utenti” e permette di associare le pagine e gli articoli ad una tipologia di utenza a scelta tra Docenti, Alunni, Genitori, Personale ATA. Gli archivi dei contenuti si possono visualizzare all’interno di una pagina attraverso shortcode.

####Opzioni shortcode:

1. **tipo**        puo' assumere i valori post o page – filtra il risultato per la tipologia 
2. **utente**      puo' assumere uno dei valori presenti nella tabella articoli → utenti	 
3. **numero**      inserire numero di articoli da visualizzare 
4. **anno**        filtra i documenti per anno, se vuoto tutti
5. **link**        puo' assumere valore si/no – visualizza o meno il link tutti i contenuti per ..
6. **ordine**
7. **riassunto**   puo' assumere valore si/no – visualizza o meno il riassunto articoli 
8. **immagine**    puo' assumere valore si/no – visualizza o meno l'immagine in evidenza assegnata all'articolo 

####Esempi di shortcode:

[destinatari tipo="post,page" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="" utente="alunni" numero="5" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="alunni" numero="" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="Personale ATA" numero="" anno="" link="" ordine=""]

[destinatari tipo="post" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="post" utente="docenti" numero="5" anno="" link="" ordine="date" riassunto="si" immagine="si"]

### EU Cookie Law 
Questa funzione offre la possibilità di visualizzare nel footer delle pagine un banner informativo inerente all'uso dei cookies.
D.lgs. 196/2003 e a seguito delle modalità semplificate per l’informativa e l’acquisizione del consenso per l’uso dei cookie pubblicata sulla Gazzetta Ufficiale n.126 del 3 giugno 2014 e relativo registro dei provvedimenti n.229 dell’8 maggio 2014.

#### Come funziona
Una volta attivato, nelle impostazioni di pasw2015 comparirà un nuovo riquadro dove sarà possibile:

1. inserire il testo descrittivo del banner

2. inserire le label link e pulsante

3. assegnare la pagina di riferimento.

####Opzioni shortcode:

1. **tipo**        questo campo puo' essere vuoto o assumere il nome del servizio es. youtube
2. **showbox**     questo campo puo' assumere valore si/no, mostra o nasconde il messaggio di blocco contenuto
3. **privacy**     questo campo puo' essere vuoto o assumere l'url della pagina privacy del fornitore servizio es. http://link pagina privacy youtube

##Videotutorial, Youtube
* [Creazione e gestione dell'area riservata](https://https://www.youtube.com/watch?v=81klU7yEJX8&feature=youtu.be), a cura di Christian Ghellere

#### Alternative
Come alternativa si consiglia il plugin **EU Cookie Law** (https://wordpress.org/plugins/eu-cookie-law/) aggiornato da Marco Milesi