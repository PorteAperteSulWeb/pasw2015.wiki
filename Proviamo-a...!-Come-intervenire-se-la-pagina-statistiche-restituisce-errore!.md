Il sistema di configurazione di GoogleAnalytics creato e adattato per Pasw2015 da Marco Milesi è molto sicuro e perfetto.
Può capitare però che nel configurare il sistema di monitoraggio dei nostri siti non si proceda correttamente, portandoci a fare ripetute prove senza ottenere il risultato desiderato.
Presupponendo che siano stati effettuati tutti i passaggi di registrazione e di configurazione, come indicato nella [precedente guida](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Configurare-Google-Analytics), vediamo come risolvere!
Nel caso in cui nel nostro sito la pagina statistiche restituisca errore<img src="http://i64.tinypic.com/144chmx.png" border="0" alt="errore"></a>  
proviamo a cambiare versione del tema in uso:
da pasw2015 - 1.6.6 aggiorniamo  a master procedendo in questo modo:
bacheca>aspetto>temi>dettagli>another version>menù chose a version >master
<p><img src="http://i64.tinypic.com/29yqet0.png" border="0" alt="aspetto-temi"></a></p>
<img src="http://i64.tinypic.com/20hws5v.png" border="0" alt="dettagli-tema"></a>
<p><img src="http://i66.tinypic.com/15refrd.png" border="0" alt="versione-master"></a></p>

*In questo caso ho riquadrato di giallo “attiva”, perché significa che è attivo un tema child, per il momento in attesa di risoluzione del problema, scarichiamo la versione master senza attivarla.
In impostazione del tema controlliamo che i dati siano tutti corretti, salviamo! 
Verifichiamo se le modifiche effettuate abbiamo avuto esito positivo!
Può succedere però che ancora la pagina statistiche restituisca una serie di errori o appaia una “pagina trasparente”!
<img src="http://i63.tinypic.com/2a6ttp0.png" border="0" alt="pagina-trasparente"></a>
## Procediamo in questo modo:	
accediamo alla dashboard di Google Analytics e verifichiamo (gestione utenti)se è stato aggiunto l’account  assegnato in modalità di lettura 
Indirizzo email: 576457711209-4buphlu09fg6rakbpraf5qpe7hov7uri@developer.gserviceaccount.com
<img src="http://i63.tinypic.com/maawt2.png" border="0" alt="account-ga"></a>
Accediamo nuovamente alla bacheca del nostro sito, <strong>disattiviamo il child</strong>, scarichiamo la versione pasw2015-1.6.6 e attiviamola 
<p><img src="http://i64.tinypic.com/29yqet0.jpg" border="0" alt="aspetto-temi"></p>
<p><img src="http://i66.tinypic.com/wa4pd0.png" border="0" alt="versione-tema"></p>
Andiamo in impostazioni del tema e verifichiamo se sono modificate le impostazioni di Google Analytics, cancelliamo tutti i dati (ID – username-password) memorizzati con le precedenti configurazioni, salviamo!
<p><img src="http://i66.tinypic.com/3462mw8.png" border="0" alt="versione1.6.6"></p>
A questo punto ritorniamo in “Temi” aggiorniamo nuovamente alla versione 1.6.6-master e attiviamola
<p><img src="http://i67.tinypic.com/2zjmbna.png" border="0" alt="aggiornamento-versione"></p>
 
Procediamo al corretto inserimento dei dati comparandoli con quelli forniti da Google Analytics al momento della registrazione ( console di amministrazione GA ), in particolare ID-Monitoraggio e ID-Vista. Salviamo il tutto!
 
<p><img src="http://i66.tinypic.com/2888s3c.png" border="0" alt="impostazioni-master"></p>
Aggiorniamo  la pagina “statistiche” e il monitoraggio sarà visibile con la nuova grafica ( spero :) )
<p><img src="http://i67.tinypic.com/29pz1uf.png" border="0" alt="pagina-statistiche"></p>
Un volta verificato la corretta visualizzazione della pagina, attiviamo qualora fosse presente, il tema-child precedentemente disattivato!  
<p><img src="http://i68.tinypic.com/5xjv37.png" border="0" alt="child-attivato"></p>
Se al  momento dell’attivazione del child le statistiche restituissero nuovamente errore basterà tornare in impostazioni del tema e salvare nuovamente i dati inseriti nei campi di configurazione.
<p><img src="http://i68.tinypic.com/21ju3pg.png" border="0" alt="salvataggio-impostazioni"></p>
Sarà possibile anche aggiungere una parte testuale, perché,  a differenza di Pasw2013, la pagina statistiche.php è stata resa editabile: 
<p><img src="http://i68.tinypic.com/2hi4glx.png" border="0" alt="pagina-statistiche-testo"></p>
ottenendo questo risultato:
<p><img src="http://i65.tinypic.com/4h2qtx.png" border="0" alt="statistiche-con-testo"></p>