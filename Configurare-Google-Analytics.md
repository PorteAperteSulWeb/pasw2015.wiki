Guida a cura di Caterina Toccafondi

_Questa soluzione potrebbe aumentare il rischio di accessi non autorizzati all'Account Google, quindi consigliamo di utilizzare un servizio di posta creato appositamente per GA_

##Configurare Google Analytics nel tema Pasw2015
Nel tema Pasw2015 la configurazione di Google Analytics è molto semplice perché nativamente è già tutto predisposto occorre solo personalizzare e capire in caso di restituzione di errore cosa modificare.
Ricordarsi  di creare un account google (consiglio di utilizzare uno esclusivo per l'accesso a GoogleAnalytics) e di effettuare l’accesso con le credenziali a http://www.google.it/intl/it/analytics/ , procedere con la configurazione inserendo i dati richiesti e l’url del sito da monitorare (come da precedente guida)

*vedi immagine
![registrazione](http://i57.tinypic.com/152fadc.jpg)

Una volta inseriti tutti i dati per ottenere l'ID monitoraggio occorre, <strong>importante</strong>, accedere alla console Google, con le vostre credenziali, per la creazione del progetto: 
Google Developers project (url [Google API Console - Console developers google](https://accounts.google.com/ServiceLogin/signinchooser?service=cloudconsole&osid=1&passive=true&continue=https%3A%2F%2Fconsole.developers.google.com%2Fproject&flowName=GlifWebSignIn&flowEntry=ServiceLogin) )
![](http://i63.tinypic.com/350o2n4.jpg)
Procedere alla creazione del progetto seguendo passo passo il [tutorial](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Creare-Applicazione-Google-per-uso-di-OAuth-con-api-analytics-su-pasw2015.) di <strong>Christian Ghellere.</strong>

Attenzione è necessario l'utilizzo di una tema child ([vedi tutorial](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Creare-un-Tema-Child) ), nel quale andrete a trasferire il file rinominato in <strong>ga-oauthkeyfile.p12</strong>, generato dalla creazione del progetto.
![](http://i67.tinypic.com/2z4n3gy.png)
*Ricordarsi di inserire  l’email (prelevata da Manage service accounts) nel proprio profilo google analytics e nelle impostazioni di pasw2015. 
  ![](http://i64.tinypic.com/il9fs1.png  ) 
**Accedi al profilo Google Analytics ed inserisci la mail in gestioni utenti, in modalità di lettura **
![mail](http://funkyimg.com/i/2tWP3.png)

Eseguito questa configurazione, loggarsi come amministratore ed andare in impostazioni di Pasw2015
![Impostazioni PASW2015](http://i58.tinypic.com/dwcnlg.jpg)

Inserire i codici richiesti
ID Monitoraggio
![ID Monitoraggio](http://i62.tinypic.com/vp91lj.jpg)
![](http://i61.tinypic.com/10zwrj8.jpg)

Inserire in ID-profilo l’ID-Vista
![](http://i62.tinypic.com/11kdu0y.jpg)

Proseguire con gli altri dati compresa password
![](http://i58.tinypic.com/idrax0.jpg)

Appena la personalizzazione sarà salvata la password verrà criptata ed in caso di errore non sarà più visibile come nel tema precedente, complimenti a Marco Milesi e agli autori del tema, grande innovazione.
![](http://i62.tinypic.com/29dv68g.jpg)

A questo punto occorre creare una nuova pagina, nominarla “Statistiche di accessi” o come ritenete più opportuno, e associarla al rispettivo modello “statistiche”
Nel box della pagina è possibile anche inserire un testo introduttivo, il file statistiche.php è editabile

![pagina-statistiche](http://i58.tinypic.com/2cglgmw.jpg)

![statistiche-editabile](http://i58.tinypic.com/2saxo2q.jpg)

Se tutto è andato a buon fine si dovrebbe visualizzare una pagina di refresh con i dati che si aggiornano automaticamente.
Ecco la nuova grafica
![pagina-statistiche](http://i59.tinypic.com/21lilbt.jpg)



##In caso di restituzione di errore
Verificare:
* ID Vista=non è ID Monitoraggio
* correttezza della password
* se il monitoraggio è partito (accedere a Google Analytics-in amministrazione-proprietà monitoraggio-"Stato: Ricezione dei dati")
* nell'account di posta, con il quale ti sei registrato a Google Analytics, siano attivate le app meno sicure
![app-meno-sicure](http://i59.tinypic.com/2prvk08.jpg)
* verificare se sono abilitate le API di Google Analytics: 
-accedere alla [Console di GoogleAPI](https://accounts.google.com/ServiceLogin?continue=https://console.developers.google.com/#identifier)
-inserire le stesse credenziali utilizzate per accedere a Google Analytics
-nel menù di sinistra cliccare <strong>APIs & auth</strong> e successivamente su <strong>APIs</strong>
![console API](http://i62.tinypic.com/bfnuwi.jpg)
![abilitare le API](http://i58.tinypic.com/9bkqwk.jpg)
Vedi tutorial "[Come intervenire se la pagina statistiche restituisce errore!](https://github.com/PorteAperteSulWeb/pasw2015/wiki/Proviamo-a...!-Come-intervenire-se-la-pagina-statistiche-restituisce-errore!)"
__________________________________
![](http://i67.tinypic.com/2n9ia1x.jpg)
Quest'opera di Caterina Toccafondi  è distribuita con <a href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribuzione - Condividi allo stesso modo 4.0 Internazionale.</a>