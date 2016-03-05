### Tutorial a cura di Christian Ghellere.

Google Analytics su pasw2015 funziona con OAuth2, in questo mini-tutorial vedremo come creare l’applicazione google.


1.	Colleghiamoci   alla   console   google   per   la   creazione   del   progetto.    Google Developers project  (url [https://console.developers.google.com/project ](https://console.developers.google.com/project )  )
<a href="http://it.tinypic.com?ref=350o2n4" target="_blank"><img src="http://i63.tinypic.com/350o2n4.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
 
2.	Una volta effettuato l’accesso ci si trova in una videata simile a quella sotto riportata.
<a href="http://it.tinypic.com?ref=bdmcgk" target="_blank"><img src="http://i66.tinypic.com/bdmcgk.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
 
3.	Premere su Use Google APIs (punto 1)
 <p><a href="http://it.tinypic.com?ref=25uqp2w" target="_blank"><img src="http://i66.tinypic.com/25uqp2w.jpg" border="0" alt="Image and video hosting by TinyPic"></a></p>

A questo punto la videata sarà la seguente
<p><a href="http://it.tinypic.com?ref=6qa7ls" target="_blank"><img src="http://i63.tinypic.com/6qa7ls.jpg" border="0" alt="Image and video hosting by TinyPic"></p>
 
4.	Compilare i campi identificati dai punti 2-3-4 e poi procedere con la creazione punto 5 (lo stamp sotto riportato è un esempio)
![](http://i64.tinypic.com/9h5d2t.jpg)
 

5.	Una volta creato il progetto la videata sarà questa, verificare se si è all’interno del progetto creato in precedenza (punto 6)

 ![](http://i64.tinypic.com/35commo.jpg)

6.	Ora necessita abilitare le API di analytic, per fare questo scrivere una parte del nome delle api da ricercare come da stamp (punto 7) e premere sulla voce analytic (punto 8)

 ![](http://i67.tinypic.com/2hwdvky.jpg)

7.	Premere su enable (punto 9) per abilitarle nel nostro progetto.

 ![](http://i64.tinypic.com/2njysnk.jpg)
 
8.	Una volta abilitate premere su credentials (punto 10)

![](http://i65.tinypic.com/15x4l03.jpg)

9.	Premere su create credentials (punto 11)
![](http://i64.tinypic.com/dnomj9.png)
 
 
10.	Selezionare il tipo Service account key (punto 12)
http://i65.tinypic.com/2vlpnj9.png
 
11.	Premere su select (punto 13) e selezionare New service Account (punto 14)

![]( http://i68.tinypic.com/vsp2kp.jpg)
 
12.	Inserire il nome del servizio account (punto 15) – prendere nota del service account key (punto 16)
– selezionare la tipologia della chiave (punto 17) e procedere con la creazione (punto 18)

 ![](http://i65.tinypic.com/4ugsi8.png)

13.	Una volta creato verrà chiesto di scaricare il file P12 (punto 19), ricordatevi che il file per funzionare su Pasw2015 va rinominato in ga-oauthkeyfile.p12 e caricato nella cartella del tema child
![](http://i68.tinypic.com/2ntv903.png)
 
14.	Chiudere la finestra che compare (punto 20)
![](http://i64.tinypic.com/2bo6d0.png)
 
15.	Una volta conclusa la procedura questa è la situazione che si presenta, premendo sul link Manage service accounts (punto 21) si accede ad una pagina dove è possibile reperire l’email da utilizzare nel proprio profilo google analytic e nelle impostazioni di pasw2015 (punto 22)
 
 ![](http://i64.tinypic.com/il9fs1.png  )
 

## Google Analytics

Entrare nel proprio profilo di analytics -> area amministrazione (punto 23) -> andare sulla vista delle proprie statistiche (punto 24) -> gestione utenti (punto 25)

 ![](http://i67.tinypic.com/30cc3mr.jpg)

Inserire l’email recuperata nel punto 22 e incollarla nel campo aggiungi autorizzazioni per (punto
26) – fatto questo impostare leggi e analizza (punto 27) e confermare l’azione con aggiungi (punto
28) – una volta confermato l’email sarà inserita tra quelle autorizzate (punto 29).
 
 ![](http://i63.tinypic.com/2hdqpfd.jpg)

## Pasw2015

Caricare tramite ftp il file in precedenza rinominato ga-oauthkeyfile.p12 all’interno della cartella del tema Child (punto 31)
 
![](http://i66.tinypic.com/ic7mzb.png)

Altra configurazione da eseguire è all’interno delle tema Pasw2015 -> Menù impostazioni area Google Analytics, non mi fermo sui campi id monitoraggio e id profilo, già ampiamente descritti nella guida presente sul github, a noi interessa inserire l’email recuperata nel punto 22 all’interno del campo Username (punto 32).
 
N.B. Al punto 33 viene visualizzato il messaggio <strong>Statistiche con login personale Attive</strong> (punto 33) in quanto viene eseguito un controllo sulla presenza o meno dell’email personalizzata e del file ga-oauthkeyfile.p12, detto ciò potrebbe anche esserci un errore all’interno della pagina statistiche.

 

Riporto qui di seguito alcuni errori riscontrati fino ad ora nei vari siti dove mi son collegato. 
Gli errori dall’1 al 3 sono dovuti dalla funzione copia incolla
1. ID monitoraggio con uno o più spazi vuoti dopo l’ID (non devono esserci spazi vuoti)
2. ID Profilo con uno o più spazi vuoti dopo l’ID (non devono esserci spazi vuoti)
3. Username con uno o più spazi vuoti dopo l’emai (non devono esserci spazi vuoti) Gli errori dall’1 al 3 sono dovuti dalla funzione copia incolla
4. File ga-oauthkeyfile.p12 non associato alla email riportata, questo errore viene riscontrato quando si fanno più test :-P
5. Email servizio stat non inserita nel profilo analytic
![](http://i68.tinypic.com/2hwo1o2.jpg)