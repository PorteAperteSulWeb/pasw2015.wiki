### Tutorial e creazione di template di pagina con categorie-A cura di Renata Durighello
1. Salvare in locale il file<strong> page.php</strong> e crearne due copie che verranno nominate:

    <p><strong>a. tmpl_categorypage.php</strong></p>

    <strong>b. page.php</strong>

(è possibile anche creare solo la copia per la pagina di categoria di cui al punto <strong>a.</strong>, ma è sempre bene salvare anche il file originale)

![copia-file](http://i66.tinypic.com/2m81302.jpg)

<p>2.  Aprire i due files in un editor e<br/>
a.	Aggiungere in cima al file <strong>tmpl_categorypage.php </strong>(cioè prima di <?php get_header(); ?>) il seguente codice:<br/>
<strong>
&lt;?php<br/>
/*<br/>
Template Name: Pagina con categorie <br/>
*/ <br/>
?&gt;
</strong>
<p>![modifica-categorypage](http://i64.tinypic.com/2zisk6a.jpg)<br/>
b.	Togliere dal file page.php le righe da 37 a 63, ovvero:<br/>