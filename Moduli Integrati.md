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

1. **tipo**        puo' assumere i valuri post o page – filtra il risultato per la tipologia 
2. **utente**      puo' assumere uno dei valori presenti nella tabella articoli → utenti	 
3. **numero**      inserire numero di articoli da visualizzare (**opzione attiva solo con tipo="post"**)
4. **anno**        filtra i documenti per anno, se vuoto tutti
5. **link**        puo' assumere valore si/no – visualizza o meno il link tutti i contenuti per ..
6. **ordine**
7. **riassunto**   puo' assumere valore si/no – visualizza o meno il riassunto (**opzione attiva solo con tipo="post"**)
8. **immagine**    puo' assumere valore si/no – visualizza o meno l'immagine in evidenza assegnata all'articolo (**opzione attiva solo con tipo="post"**)

####Esempi di shortcode:

[destinatari tipo="post,page" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="" utente="alunni" numero="5" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="alunni" numero="5" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="Personale ATA" numero="5" anno="" link="" ordine=""]

[destinatari tipo="post" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="post" utente="docenti" numero="5" anno="" link="" ordine="date" riassunto="si" immagine="si"]