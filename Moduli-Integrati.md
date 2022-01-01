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

#### Opzioni shortcode:

1. **tipo**        puo' assumere i valori post o page – filtra il risultato per la tipologia 
2. **utente**      puo' assumere uno dei valori presenti nella tabella articoli → utenti	 
3. **numero**      inserire numero di articoli da visualizzare 
4. **anno**        filtra i documenti per anno, se vuoto tutti
5. **link**        puo' assumere valore si/no – visualizza o meno il link tutti i contenuti per ..
6. **ordine**
7. **riassunto**   puo' assumere valore si/no – visualizza o meno il riassunto articoli 
8. **immagine**    puo' assumere valore si/no – visualizza o meno l'immagine in evidenza assegnata all'articolo 

#### Esempi di shortcode:

[destinatari tipo="post,page" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="" utente="alunni" numero="5" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="alunni" numero="" anno="" link="" ordine="date"]

[destinatari tipo="page" utente="Personale ATA" numero="" anno="" link="" ordine=""]

[destinatari tipo="post" utente="alunni" numero="5" anno="2014" link="" ordine="date"]

[destinatari tipo="post" utente="docenti" numero="5" anno="" link="" ordine="date" riassunto="si" immagine="si"]

### EU Cookie Law 

Il 3 giugno 2015 è stato il termine ultimo per mettere in regola i propri siti con la legge denominata comunamente Cookie Law.

Al fine di aiutare gli utenti di pasw è stato creato questo modulo che consente di automatizzare l’implementazione della cookie law, il modulo esegue la creazione di un banner informativo sempre in evidenza, fino all’accettazione dei cookie, e se attivato blocca in via automatica i seguenti code:

iframe – embed - object – script   

D.lgs. 196/2003 e a seguito delle modalità semplificate per l’informativa e l’acquisizione del consenso per l’uso dei cookie pubblicata sulla Gazzetta Ufficiale n.126 del 3 giugno 2014 e relativo registro dei provvedimenti n.229 dell’8 maggio 2014.

#### Come attivare il modulo

A: creare la pagina inerente alla descrizione estesa dei cookie

B: attivare il modulo da pasw2015 -> moduli

#### Impostazioni

Una volta attivato il modulo, sul menù Pasw2015 posto sulla sinistra comparirà una nuova voce di menù, cookie law info, se questa non risulta visibile eseguire un refresh della pagina.

Entrando nel menù cookie law info è possibile impostare il setting del modulo e nel particolare:

1. attivare il blocco automatico dei code che possono generare cookie

2. attivare l'accettazione dei cookie con la semplice navigazione all'interno del sito (Abilita accetta
 cookie su click), l'accesso alla pagina informativa estesa dei cookie non comporta l'accettazione dei cookie.

3. abilitare il pulsante di revoca dei cookie, se abilitato quando si accettano i cookie compare un pulsante di revoca accettazione

4. assegnare le label dei due pulsanti presenti nel banner

5. assegnare la pagina della informativa estesa dei cookie

6. agire sull'aspetto e posizione del banner

7. assegnare un nome al cookie di accettazione

8. personalizzare i messaggi delle varie componenti (banner informativa breve – messaggio di blocco in articoli / pagine – messaggio di blocco nei widget [visto che il widget di norma hanno spazio ridotto ho voluto dare la possibilità di inserire un messaggio ridotto])

#### Shortcode:

il modulo permette di utilizzare due shortcode

**[cookie] [/cookie]** permette di bloccare il codice all'interno dello shortcode, questo shortcode ha le seguenti opzioni:

1. **tipo**        questo campo puo' essere vuoto o assumere il nome del servizio es. youtube
2. **showbox**     questo campo puo' assumere valore si/no, mostra o nasconde il messaggio di blocco contenuto

3. **privacy**     questo campo puo' essere vuoto o assumere l'url della pagina privacy del fornitore servizio es. http://link pagina privacy youtube

**[cookie-control]** da inserire di norma nella pagina della informativa estesa, visualizza lo stato dell'accettazione o meno dei cookie e l'eventuale revoca consenso

## Videotutorial, Youtube
* [Modulo EU Law Cookie](https://www.youtube.com/watch?v=81klU7yEJX8), a cura di Christian Ghellere
* [Modulo EU Law Cookie Nuova versione (Pasw2015 v.1.6.3)](https://www.youtube.com/watch?v=3Z4tAZ4CGYI), a cura di Christian Ghellere

#### Alternative
Come alternativa si consiglia il plugin **EU Cookie Law** (https://wordpress.org/plugins/eu-cookie-law/) aggiornato da Marco Milesi