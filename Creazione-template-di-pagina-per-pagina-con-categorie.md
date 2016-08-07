### Tutorial e creazione di template di pagina con categorie-A cura di Renata Durighello
1. Salvare in locale il file<strong> page.php</strong> e crearne due copie che verranno nominate:

    <p><strong>a. tmpl_categorypage.php</strong></p>

    <strong>b. page.php</strong>

(è possibile anche creare solo la copia per la pagina di categoria di cui al punto <strong>a.</strong>, ma è sempre bene salvare anche il file originale)

![copia-file](http://i66.tinypic.com/2m81302.jpg)
![rinomina-file](http://i66.tinypic.com/30bis29.jpg)
<p>2.  Aprire i due files in un editor e<br/>
a.	Aggiungere in cima al file <strong>tmpl_categorypage.php </strong> (cioè prima di &lt;?php get_header(); ?&gt;) il seguente codice:<br/>
<strong>
&lt;?php<br/>
/*<br/>
Template Name: Pagina con categorie <br/>
*/ <br/>
?&gt;
</strong>
<br/>
<a href="http://it.tinypic.com?ref=2hyb152" target="_blank"><img src="http://i66.tinypic.com/2hyb152.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
<br/>

b.	Togliere dal file <strong>page.php</strong> le righe da 37 a 63, ovvero:<br/>

<strong>&lt;?php<br/>
$TitoloPagina=$post-&gt;post_title;<br/>
if ( get_option('pasw_catpage') != 0 &amp;&amp; get_post_meta($post-&gt;ID, 'usrlo_pagina_categoria', true)!=-1 ) { <br/>
$categoria_pagina = get_post_meta($post-&gt;ID, 'usrlo_pagina_categoria', true); <br/>
if(isset($categoria_pagina)){ <br/>
echo '&lt;div class="clear"&gt;&lt;/div&gt; <br/>
&lt;div class="pagecat"&gt;'; <br/>
<br/>
$category_link = get_category_link( $categoria_pagina ); <br/>
echo '&lt;a style="float:right;padding: 20px;" href="' . esc_url( $category_link ) . '" title="Tutte le ' .   <br/> get_cat_name( $categoria_pagina) . '"&gt;Visualizza tutto &amp;raquo;&lt;/a&gt;'; <br/>
</strong><strong>
echo '&lt;h3&gt;Ultimi 5 articoli pubblicati in "' . strtolower ( get_cat_name( $categoria_pagina)) . "&lt;/h3&gt;'; 
<br/>
global $post; <br/> 
$myposts = get_posts('numberposts=5&amp;category='.$categoria_pagina); <br/>
foreach($myposts as $post) : <br/>
setup_postdata($post); <br/>
global $more; <br/>
$more = 0; <br/>
?&gt; <br/>
&lt;h4&gt;&lt;span class="hdate"&gt;&lt;?php the_time('j M Y') ?&gt;&lt;/span&gt; &lt;a href="&lt;?php  <br/> the_permalink(); ?&gt;"&gt;&lt;?php the_title(); ?&gt;&lt;/a&gt;&lt;/h4&gt; <br/>
&lt;?php the_excerpt(); <br/>
endforeach; <br/>
</strong><strong>
echo '&lt;/div&gt;'; <br/>
} <br/>
} <br/>
?&gt; <br/>
</strong>
<p>
<a href="http://it.tinypic.com?ref=v9bud" target="_blank"><img src="http://i66.tinypic.com/v9bud.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
</p>
<p>

3.	Caricare i due file <strong>tmpl_categorypage.php </strong> e <strong>page.php</strong> all’interno della cartella del proprio tema child: wordpress leggerà il file page.php modificato al posto dell’originale. <br/>
Se non si possiede un child è possibile caricare i due file nella cartella del tema Pasw2015 (scelta ovviamente sconsigliata), sovrascrivendo il file page.php originale.</p>
![trasferimento-file](http://i64.tinypic.com/2crk1og.jpg)
<p>4.	Ricordarsi di scegliere il template di pagina “Pagina con categorie” nel box attributi pagina.<br/>
![template-page con categorie](http://i64.tinypic.com/10p6kit.jpg)

***

Chi avesse necessità di creare un tema-child da [questo link](https://github.com/Cate55/pasw2015/commit/50822ae2ff11183ed1c13c68406ef3667a2bd408) è possibile scaricare il child, cliccando su "1 changed file", con all'interno i file.php già modificati e il foglio di style.css senza personalizzazioni.
***
![](http://i67.tinypic.com/2n9ia1x.jpg) <br/>
Quest'opera di Renata Durighello  è distribuita con <a href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribuzione - Condividi allo stesso modo 4.0 Internazionale.</a>
