Il sistema di configurazione di GoogleAnalytics creato e adattato per Pasw2015 da Marco Milesi è molto sicuro e perfetto.
Può capitare però che nel configurare il sistema di monitoraggio dei nostri siti non si proceda correttamente, portandoci a fare ripetute prove senza ottenere il risultato desiderato.

Presupponendo che siano stati effettuati tutti i passaggi di registrazione e di configurazione, come indicato nella [precedente guida](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Configurare-Google-Analytics), vediamo come risolvere!
Nel caso in cui nel nostro sito la pagina statistiche restituisca errore<a href="http://it.tinypic.com?ref=144chmx" target="_blank"><img src="http://i64.tinypic.com/144chmx.png" border="0" alt="errore"></a>  
proviamo a cambiare versione del tema in uso:
da pasw2015 - 1.6.6 aggiorniamo  a master
bacheca>aspetto>temi>dettagli>another version>menù chose a version >master
 <a href="http://it.tinypic.com?ref=29yqet0" target="_blank"><img src="http://i64.tinypic.com/29yqet0.png" border="0" alt="aspetto-temi"></a>
<a href="http://it.tinypic.com?ref=20hws5v" target="_blank"><img src="http://i64.tinypic.com/20hws5v.png" border="0" alt="dettagli-tema"></a>
 <a href="http://it.tinypic.com?ref=15refrd" target="_blank"><img src="http://i66.tinypic.com/15refrd.png" border="0" alt="Image and video hosting by TinyPic"></a>
*In questo caso ho riquadrato di giallo “attiva”, perché significa che è attivo un tema child, per il momento in attesa di risoluzione del problema, scarichiamo la versione master senza attivarla.
In impostazione del tema controlliamo che i dati siano tutti corretti, salviamo! 
Verifichiamo se le modifiche effettuate abbiamo avuto esito positivo!
Può succedere però che ancora la pagina statistiche restituisca una serie di errori o appaia una “pagina trasparente”!
<a href="http://it.tinypic.com?ref=2a6ttp0" target="_blank"><img src="http://i63.tinypic.com/2a6ttp0.png" border="0" alt="Image and video hosting by TinyPic"></a>
## Procediamo in questo modo:	
accediamo alla dashboard di Google Analytics e verifichiamo (gestione utenti)se è stato aggiunto l’account  assegnato in modalità di lettura 
Indirizzo email: 576457711209-4buphlu09fg6rakbpraf5qpe7hov7uri@developer.gserviceaccount.com
<a href="http://it.tinypic.com?ref=maawt2" target="_blank"><img src="http://i63.tinypic.com/maawt2.png" border="0" alt="account-ga"></a>
Accediamo nuovamente alla bacheca del nostro sito, <strong>disattiviamo il child</strong>, scarichiamo la versione pasw2015-1.6.6 e attiviamola 
<a href="http://it.tinypic.com?ref=29yqet0" target="_blank"><img src="http://i64.tinypic.com/29yqet0.jpg" border="0" alt="aspetto-temi"></a>
 <a href="http://it.tinypic.com?ref=wa4pd0" target="_blank"><img src="http://i66.tinypic.com/wa4pd0.png" border="0" alt="versione-tema"></a>
Andiamo in impostazioni del tema e verifichiamo se sono modificate le impostazioni di Google Analytics, cancelliamo tutti i dati (ID – username-password) memorizzati con le precedenti configurazioni, salviamo!
 <a href="http://it.tinypic.com?ref=3462mw8" target="_blank"><img src="http://i66.tinypic.com/3462mw8.png" border="0" alt="versione1.6.6"></a>
A questo punto ritorniamo in “Temi” aggiorniamo nuovamente alla versione 1.6.6-master e attiviamola
<a href="http://it.tinypic.com?ref=2zjmbna" target="_blank"><img src="http://i67.tinypic.com/2zjmbna.png" border="0" alt="aggiornamento-versione"></a>
 
Procediamo al corretto inserimento dei dati comparandoli con quelli forniti da Google Analytics al momento della registrazione ( console di amministrazione GA ), in particolare ID-Monitoraggio e ID-Vista. Salviamo il tutto!
 
 <a href="http://it.tinypic.com?ref=2888s3c" target="_blank"><img src="http://i66.tinypic.com/2888s3c.png" border="0" alt="impostazioni-master"></a>
Aggiorniamo  la pagina “statistiche” e il monitoraggio sarà visibile con la nuova grafica ( spero :) )
 <a href="http://it.tinypic.com?ref=29pz1uf" target="_blank"><img src="http://i67.tinypic.com/29pz1uf.png" border="0" alt="pagina-statistiche"></a>
Un volta verificato la corretta visualizzazione della pagina, attiviamo qualora fosse presente, il tema-child precedentemente disattivato!  
<a href="http://it.tinypic.com?ref=5xjv37" target="_blank"><img src="http://i68.tinypic.com/5xjv37.png" border="0" alt="child-attivato"></a>
Se al  momento dell’attivazione del child le statistiche restituissero nuovamente errore basterà tornare in impostazioni del tema e salvare nuovamente i dati inseriti nei campi di configurazione.
<a href="http://it.tinypic.com?ref=21ju3pg" target="_blank"><img src="http://i68.tinypic.com/21ju3pg.png" border="0" alt="salvataggio-impostazioni"></a>
Sarà possibile anche aggiungere una parte testuale, perché,  a differenza di Pasw2013, la pagina statistiche.php è stata resa editabile: 
<a href="http://it.tinypic.com?ref=2hi4glx" target="_blank"><img src="http://i68.tinypic.com/2hi4glx.png" border="0" alt="pagina-statistiche-testo"></a>
ottenendo questo risultato:
<a href="http://it.tinypic.com?ref=4h2qtx" target="_blank"><img src="http://i65.tinypic.com/4h2qtx.png" border="0" alt="statistiche-con-testo"></a>