# Chargement asynchrone, progressif en lazyload des scripts de partenaires

On a souvent le cas de chargements de widgets, scripts, pubs, vidéos, contenus supers lourds, à base de JavaScript contenant du document.write - urgh - de html5 qui ramenent du CSS, JS et images - y parait que c'est mieux que flash - de bidules synchrone etc qui se mettent à télécharger des dizaines, même des centaines de fichiers.


Le tout pouvant aller chercher dans les **mégaoctets**.

Et donc forcement, ça décalle autant le chargement de notre page ! Snif :(

Le document ne sera pas chargé completement tant que ça n'est pas fait.

Pire, il peut même bloquer du contenu derrière lui dans le DOM qui pourrait être nécessaie à l'affichage de la page.


On a bien souvent pas pu y faire grand chose, car **on a pas le main sur le contenu** et on est bien embêté quand un des script potentiellement fait du document.write.


Du coup on essaye de faire une **iframe** avec un src, mais régulierement il y a besoin de variables de la page, et c'est compliqué d'appeller l'iframe même en **ajax** si il faut passer le contexte. 

Et surtout ça rajoute un **appel réseau**.

Ou alors on essaye de faire une iframe avec un **srcdoc**, mais mettre tout le html de notre bazar dans un petit attribut HTML, c'est vite super galère et impossible à échaper avec les **guillemets**.

Et puis après il faut gérer l'affichage ou non de l'iframe pour le **flickering**.

Sa **hauteur** également pour éviter de prendre de la plage pour rien, hors on ne connait pas à l'avance la taille...


Bref il fallait toujours improviser une nouvelle solution et s'arracher les cheveux. Ou pire, **dupliquer** du code dans la page.


Je vous présente donc mon nouveau couteau suisse du chargement asychrone et même carrément **lazyloadé** de ben ... tout ce que vous voulez.

C'est beau - enfin moi j'aime bien - ça marche partout (même IE7+, damn!) et tout ça pour une initialisation de moins de **2 milisecondes** (si-si) chargement initial de moins de **10kb** (1.2kb si vous pouvez vous passer de IE) sans aucun appel réseau supplémentaire à votre code JS déjà éxistant - puisque vous compilez déjà tout vos JS en un seul ;) et donc après c'est en cache donc c'est pas cher payé.


Comparé à certains widgets que j'ai vu, qui à eux seuls déclenchent pendant 20 secondes 400 appels pour presque 2 mo, vous vous imaginez bien le gain au chargement de la page.


Comment c'est-y que ça marche ?

- Un script **asynchrone** qui branche un lazyload - avec l api **IntersectObserver** (qui est ce qui se fait de mieux pour surveiller le scroll et les collisions avec le **viewport** pour pas non plus pénaliser dès qu'on scroll)

- Une balise html par contenu à charger. Elle contient elle même une balise **script**, de **type html**, c'est un détail important pour pas interpréter le code dès le début.

- A chaque fois qu'un contenu rentre dans le **viewport**, ça génère une **iframe**, ça lui met en attribut **srcdoc** le contenu HTML de la balise script, et ça l'injecte dans la div.

- Une fois l'iframe chargée entièrement, elle est **redimensionnée** en hauteur.
Et voilà, le tour est joué, ça réponds à toutes les problèmatiques évoquées plus haut.




## Donc sans plus attendre, voici la recette !


### On ajoute une petite balise asynchrone en bas de page par exemple c'est parfait.

Code asynchrone - 1.2kb (la version avec commentaire et timings est dispo en code source, je vous invite à ouvrir votre console pour vérifier par vous même les timings)

On remarquera un petit tableau d'options:

- sel: le sélecteur des codes à charger en asynchrone
- margin: décallage - supérieur et inférieure - au lazyload à partir du quel on charge l'iframe (0px pour que ça charge que quand le contenu se trouve dans le viewport)

La marge est aussi inférieure au cas ou on est chargé par le bas et qu'on scroll vers le haut

    'use strict';
    var opt = {
        sel: '.iframe-srcdoc',
        margin: '250px'
    }
    document.addEventListener('DOMContentLoaded', function(event) {

        var intersectionObserver = new IntersectionObserver(function(entries) {
            entries.forEach(function(entry){

                if (entry.intersectionRatio <= 0) return;

                var iframe = document.createElement('iframe'),
                    srcdoc = entry.target.firstElementChild;
                iframe.setAttribute('srcdoc', srcdoc.text);
                iframe.setAttribute('scrolling', 'no');
                iframe.addEventListener('load', function(){
                    iframe.style.height = iframe.contentWindow.document.body.offsetHeight + 'px';
                });
                entry.target.insertBefore(iframe, srcdoc);

                intersectionObserver.unobserve(entry.target);
            });
        }, {
            rootMargin: opt.margin + ' 0px ' + opt.margin + ' 0px'
        });

        document.querySelectorAll(opt.sel).forEach(function(diviframe) {
            intersectionObserver.observe(diviframe);
        });
    });


### On ajoute un peu de CSS à notre page - si vous avez moyen de compiler ça dans votre css global c'est parfait

    .iframe-srcdoc iframe {
        width: 100%;
        border: none;
        margin: 0;
        padding: 0;
    }

### Et bien entendu, au niveau de chaque ancienne balise script, widget, iframe, que sais-je encore, que vous voulez charger proprement, voici le petit bout de HTML à mettre

    <div class="iframe-srcdoc"><script type="text/html"><!DOCTYPE html>
        <html>
        <head><meta charset="utf-8"><style type="text/css">html, body{padding:0;margin:0}</style>
        </head><body>
            [[VOTRE CONTENU ICI]]
        </body>
    </html></script></div>

Attention, le contenu s'il doit lui même contenir des balises script, il faut encoder la balise fermante, pour pas que le navigateur croit à la fermeture de notre balise type html.
Donc `<script>` devient `&lt;script>` 

## Documentations

[https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)

[https://html.spec.whatwg.org/multipage/iframe-embed-object.html#attr-iframe-srcdoc](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#attr-iframe-srcdoc)


## Polyfills - code mort pour les navigateurs récents 

**A utiliser absolument pour le support de IE et certains browser mobile**, CF compatiblité sur les pages de docs citées précédement


### Lazyload - 7.1kb gzip

[https://github.com/w3c/IntersectionObserver/blob/gh-pages/polyfill/intersection-observer.js](https://github.com/w3c/IntersectionObserver/blob/gh-pages/polyfill/intersection-observer.js)

### Srcdoc - 1.3kb gzip

[https://github.com/jugglinmike/srcdoc-polyfill/blob/master/srcdoc-polyfill.min.js](https://github.com/jugglinmike/srcdoc-polyfill/blob/master/srcdoc-polyfill.min.js)


## Timings 
- création de l'écouteur de chargement du DOM 0.03 milliseconds.
- création de de l'observer 0.80 milliseconds.
- ajout des écouteurs à l'observer 1.03 milliseconds.
total 1,86 ms au chargement de la page
+ environ 5 ~ 10 ms / iframe approchant le viewport

### Poid total: 9,6kb
