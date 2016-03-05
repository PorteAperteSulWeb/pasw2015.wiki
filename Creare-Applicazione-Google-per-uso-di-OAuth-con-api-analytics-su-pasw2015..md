### Tutorial a cura di Christian Ghellere.

Google Analytics su pasw2015 funziona con OAuth2, in questo mini-tutorial vedremo come creare l’applicazione google.


1.	Colleghiamoci   alla   console   google   per   la   creazione   del   progetto.    Google Developers project  (url [https://console.developers.google.com/project ](https://console.developers.google.com/project )  )
<a href="http://it.tinypic.com?ref=350o2n4" target="_blank"><img src="http://i63.tinypic.com/350o2n4.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
 
2.	Una volta effettuato l’accesso ci si trova in una videata simile a quella sotto riportata.
<a href="http://it.tinypic.com?ref=bdmcgk" target="_blank"><img src="http://i66.tinypic.com/bdmcgk.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
 
3.	Premere su Use Google APIs (punto 1)

 <a href="http://it.tinypic.com?ref=25uqp2w" target="_blank"><img src="http://i66.tinypic.com/25uqp2w.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

A questo punto la videata sarà la seguente

 
 

4.	Compilare i campi identificati dai punti 2-3-4 e poi procedere con la creazione punto 5 (lo stamp sotto riportato è un esempio)
<a href="http://it.tinypic.com?ref=9h5d2t" target="_blank"><img src="http://i64.tinypic.com/9h5d2t.png" border="0" alt="Image and video hosting by TinyPic"></a>
 

5.	Una volta creato il progetto la videata sarà questa, verificare se si è all’interno del progetto creato in precedenza (punto 6)

 
 
6.	Ora necessita abilitare le API di analytic, per fare questo scrivere una parte del nome delle api da ricercare come da stamp (punto 7) e premere sulla voce analytic (punto 8)

 

7.	Premere su enable (punto 9) per abilitarle nel nostro progetto.

 
 
8.	Una volta abilitate premere su credentials (punto 10)

 

9.	Premere su create credentials (punto 11)

 
 
10.	Selezionare il tipo Service account key (punto 12)

 
11.	Premere su select (punto 13) e selezionare New service Account (punto 14)

 
 
12.	Inserire il nome del servizio account (punto 15) – prendere nota del service account key (punto 16)
– selezionare la tipologia della chiave (punto 17) e procedere con la creazione (punto 18)

 
13.	Una volta creato verrà chiesto di scaricare il file P12 (punto 19), ricordatevi che il file per funzionare su Pasw2015 va rinominato in ga-oauthkeyfile.p12 e caricato nella cartella del tema child
 
 
14.	Chiudere la finestra che compare (punto 20)

 
15.	Una volta conclusa la procedura questa è la situazione che si presenta, premendo sul link Manage service accounts (punto 21) si accede ad una pagina dove è possibile reperire l’email da utilizzare nel proprio profilo google analytic e nelle impostazioni di pasw2015 (punto 22)
 
 
 
 

Google Analytics

Entrare nel proprio profilo di analytics -> area amministrazione (punto 23) -> andare sulla vista delle proprie statistiche (punto 24) -> gestione utenti (punto 25)

 

Inserire l’email recuperata nel punto 22 e incollarla nel campo aggiungi autorizzazioni per (punto
26) – fatto questo impostare leggi e analizza (punto 27) e confermare l’azione con aggiungi (punto
28) – una volta confermato l’email sarà inserita tra quelle autorizzate (punto 29).
 
 

Pasw2015

Caricare tramite ftp il file in precedenza rinominato ga-oauthkeyfile.p12 all’interno della cartella del tema Child (punto 31)
 

Altra configurazione da eseguire è all’interno delle tema Pasw2015 -> Menù impostazioni area Google Analytic, no mi fermo sui campi id monitoraggio e id profilo, già ampiamente descritti nella guida presente sul github, a noi interessa inserire l’email recuperata nel punto 22 all’interno del campo Username (punto 32).
 
N.B. Al punto 33 viene visualizzato il messaggio Statistiche con login personale Attive (punto 33) in quanto viene eseguito un controllo sulla presenza o meno dell’email personalizzata e del file ga- oauthkeyfile.p12, detto cio’ potrebbe anche esserci un errore all’interno della pagina statistiche.

 

Riporto qui di seguito alcuni errori riscontrati fino ad ora nei vari siti dove mi son collegato. Gli errori dall’1 al 3 sono dovuti dalla funzione copia incolla
1.	ID monitoraggio con uno o più spazi vuoti dopo l’ID (non devono esserci spazi vuoti)
2.	ID Profilo con uno o più spazi vuoti dopo l’ID (non devono esserci spazi vuoti)
3.	Username con uno o più spazi vuoti dopo l’emai (non devono esserci spazi vuoti) Gli errori dall’1 al 3 sono dovuti dalla funzione copia incolla
4.	File ga-oauthkeyfile.p12 non associato alla email riportata, questo errore viene riscontrato quando si fanno più test :-P
5.	Email servizio stat non inserita nel profilo analytic
