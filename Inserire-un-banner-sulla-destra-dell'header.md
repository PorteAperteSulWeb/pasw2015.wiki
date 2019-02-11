<h2>Vediamo come inserire un logo/banner sulla destra dell'header customizzabile.</h2>
Ricreiamo una situazione analoga a quella esistente del tema pasw2015 di Marco Milesi con personalizzazione del customizer e l'aggiunta di una nuova sezione con i vari settaggi.
Andremo a modificare i file caricati nel tema-child e precisamente
<ol>
 	<li>nel header.php  esattamente inseriremo nel &lt;div id="header-interno"&gt; una nuova classe che chiameremo, per differenziarla dal logo del sito, &lt;div id="headerbanner"&gt;</li>
 	<li>modifica del file function.php <span class="text_exposed_show">con registrazione della funzione e i vari settaggi </span></li>
 	<li>inserimento della proprietà CSS in "CSS aggiuntivo" di WordPress</li>
</ol>
<h2>Vediamo nel dettaglio</h2>
Per prima cosa scarichiamo in locale il file header.php e inseriamo lo snippet necessario per richiamare l'immagine (in questo caso il logo-repubblica) e  il <span class="st">template tag per i percorsi</span>

Trascrivo di seguito lo snippet aggiunto, troverente comunque a fondo articolo il link per il download dei file modificati

<div id="header-interno">

        <a href="<?php bloginfo('url'); ?>"><img style="max-height:100px;" src="<?php echo get_option('pasw_logo'); ?>" alt="" class="logo"/></a>
        
		<div id="headerbanner">
			 <?php if(get_theme_mod('pasw2015_banner_image', '')!= ''){?>

        <a href="<?php bloginfo('url'); ?>"><img style="max-height:100px;" src="<?php echo get_theme_mod('pasw2015_banner_image', ''); ?>" alt="<?php echo get_theme_mod('pasw2015_banner_alt_text', ''); ?>">

      <?php  } else {?>

        <a href="<?php bloginfo('url'); ?>"><img style="max-height:110px;" src="<?php echo get_template_directory_uri(); ?>/images/repubblica-italiana.png" alt="banner sito">

      <?php } ?>
      </a>

	</div>

*****************************************************************

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-header.png"><img class="alignnone wp-image-2959 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-header.png" alt="" width="85%" /></a>

Andiamo ad uploadare il nostro file modificato nel tema-child (per chi non avesse un child può sovrascrivere i file del tema, ma avendo cura di fare  un backup preventivo e tenendo presente che le modifiche andranno perse con un eventuale aggiornamento)

A questo punto avremo una situazione più o meno così, il logo-repubblica  al centro e titolo del sito che sfasa

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/header-senza-css.png"><img class="alignnone wp-image-2960 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/header-senza-css.png" alt="header-senza-css" width="85%" /></a>

Andiamo a sistemare il css:
<strong>bacheca&gt;aspetto&gt;personalizza&gt;css aggiuntivo</strong>

avendo creato una nuova classe la regola sarà:

#headerbanner {

	float:right;

	margin-left:5px;

}

se volessimo aumentare o centrare verticalmente possiamo aggiungere un margin-top (dipende anche dal height dell'header):

#headerbanner {

float:right;
margin-left:5px;
margin-top: 6px;

}



<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-css-aggiuntivo.png"><img class="alignnone size-medium wp-image-2967" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-css-aggiuntivo-300x285.png" alt="img-css-aggiuntivo" width="300" height="285" /></a>

questo il risultato

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/header-banner-ok.png"><img class="alignnone wp-image-2963 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/header-banner-ok.png" alt="header-banner-ok" width="85%" /></a>
<h3>Procediamo a customizzare</h3>
Per avere una panoramica su tutte le funzionalità del customizer di WordPress basta accedere a questo <a href="https://codex.wordpress.org/Theme_Customization_API">link</a>

Vediamo come utilizzarle nel nostro caso

Apriamo in locale il file function.php già presente nel tema child ed inseriamo la registrazione della funzione con all'interno delle graffe tutti settaggi e la legheremo ad una action (da notare che il file function.php del tuo child si presenta solo con la funzione che indica a WordPress quale stili caricare del tema genitore)

/* Add customizer settings
-------------------------------------------------------- */

function pasw2015_customize_register($wp_customize){


  $wp_customize->add_section('pasw2015_banner', array(

      'title' => __('Banner', 'pasw2015'),

      'description' => __('All the info about the banner', 'pasw2015'),

      'priority' => 20

    )

  );


  /* Banner Image */


  $wp_customize ->add_setting('pasw2015_banner_image', array( 'default' => ''));

  $wp_customize ->add_control( new WP_Customize_Image_Control( $wp_customize, 'pasw2015_banner_image', array(

    'section' => 'pasw2015_banner',

    'label' => __('Banner Image', 'pasw2015'),

    'settings' => 'pasw2015_banner_image'

  )));


  /* Banner alt text */


  $wp_customize ->add_setting('pasw2015_banner_alt_text', array( 'default' => 'Banner right'));

  $wp_customize ->add_control('pasw2015_banner_alt_text', array(

    'section' => 'pasw2015_banner',

    'label' => __('Banner alt text', 'pasw2015'),

    'type' => 'text'

  ));



}


add_action('customize_register', 'pasw2015_customize_register');




<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-function.png"><img class="alignnone wp-image-2966 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/img-function.png" alt="img-function" width="85%" /></a>

Salviamo il file e trasferiamolo via ftp nel tema-child.
Ecco che nel customizer avrai il nuovo modulo con possibilità di cambiare immagine secondo le tue esigenze.

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/banner-customize.png"><img class="alignnone size-medium wp-image-2969" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/banner-customize-273x300.png" alt="banner-customize" width="273" height="300" /></a>

La funzione 'if',  inserita nel file header.php, indica a WordPress che se (if) il campo è diverso da vuoto "vai a mostrare l'immagine customizzata, altrimenti (else) vai a visualizzare l'immagine impostata" (nel nostro caso logo-repubblica)

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/cambia-img.png"><img class="alignnone wp-image-2970 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/cambia-img.png" alt="cambia-img" width="85%" /></a>

Il campo "alt text" permette di settare l'attributo alt:

da "ispeziona " (browser Google Chrome) o da "analizza elemento" (browser Firefox) notiamo il settaggio corretto

<a href="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/alt-text.png"><img class="alignnone wp-image-2971 size-full" src="http://www.scuolacooperativa.net/wp3-social/wp-content/uploads/2019/02/alt-text.png" alt="alt-text" width="85%" /></a>

Questa la <a href="http://catewp3.altervista.org/home-2/">demo</a> , da <a href="http://catewp3.altervista.org/banner-right-customize/">questa pagina</a> è possibile scaricare una cartella zippata con gli snippet già "confezionati" per essere inseriti nei file.php e la proprietà css per essere aggiunta al foglio di style.
<h2>Raccomandazioni</h2>
<ul>
 	<li><span class="text_exposed_show">inserire le modifiche possibilmente nel child</span></li>
 	<li><span class="text_exposed_show">testate prima in locale oppure su un sito di prova;</span></li>
 	<li><span class="text_exposed_show">gli snippet condivisi sono stati salvati in .php e .css apriteli con un buon editor di testo (NotePad++) </span></li>
</ul>
Per qualsiasi chiarimento<a href="mailto:catetoccafondi@gmail.com"> contattami</a> senza problemi!
--------------------------------------------------------------------------

**Indicazioni, suggerimenti, tutorial per la relizzazioni di codici sono a cura di 

<img src="http://i64.tinypic.com/elelcg.png" border="0" alt="Image and video hosting by TinyPic"></a>[MARCHETTI DESIGN-Andrea Marchetti](https://www.marchettidesign.net/chi-sono/)