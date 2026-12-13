---
layout: "app--manual-revel"
app: "revel"
title: "Écrans et états"
slug: "revel-manual-screens-states"
topic: "screens-states"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Apparence"
chapter_start: false
summary: ""
cover: ""
lead: "Ajuster le site pour tablettes et téléphones, et styler les états survol, appui ou page en cours."
seo:
  title: "Écrans et états — Manuel de Revel"
  description: "Ajuster le site pour tablettes et téléphones, et styler les états survol, appui ou page en cours."
sections:
  - id: "adjust-a-page-for-phones"
    title: "Ajuster une page pour les téléphones"
  - id: "hide-an-element-on-one-screen"
    title: "Masquer un élément sur un écran"
  - id: "stack-columns-on-phones"
    title: "Empiler les colonnes sur téléphone"
  - id: "add-your-own-screen-width"
    title: "Ajouter votre propre largeur d'écran"
  - id: "style-the-hover-state"
    title: "Styler l'état survol"
  - id: "change-a-part-when-its-card-is-hovered"
    title: "Changer une partie quand sa carte est survolée"
  - id: "other-states"
    title: "Autres états"
related:
  - "revel-manual-styles-panel"
  - "revel-manual-components"
  - "revel-manual-animations"
---
<figure class="manual-shot"><img src="/media/manual/revel/fr/screens.webp" alt="L&#x27;éditeur sur l&#x27;écran téléphone" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Les écrans en haut de l'éditeur : ce que vous réglez vaut pour cet écran et les plus petits.</figcaption></figure>
<h2 id="adjust-a-page-for-phones">Ajuster une page pour les téléphones</h2>
<ol><li>En haut de l'éditeur, cliquez sur l'écran téléphone (ou tablette).</li><li>Sélectionnez un élément et changez ses styles : ils ne valent que pour cet écran et les plus petits. Les valeurs réglées sur un écran plus large sont en orange.</li><li>Revenez à l'écran ordinateur : rien n'y a changé.</li></ol>
<h2 id="hide-an-element-on-one-screen">Masquer un élément sur un écran</h2>
<p>Sur cet écran, sélectionnez l'élément, <strong>Disposition</strong> › <strong>Affichage</strong> › <strong>Masqué</strong>. Sur les écrans plus larges, il reste visible.</p>
<h2 id="stack-columns-on-phones">Empiler les colonnes sur téléphone</h2>
<p>Sur l'écran téléphone, sélectionnez la pile et réglez <strong>Direction</strong> sur <strong>Verticale</strong>, ou les <strong>Colonnes</strong> d'une grille sur 1.</p>
<h2 id="add-your-own-screen-width">Ajouter votre propre largeur d'écran</h2>
<ol><li>Cliquez sur <strong>Gérer les points de rupture</strong> à côté des écrans.</li><li><strong>Ajouter</strong>, puis choisissez <strong>Jusqu'à</strong> (écrans plus petits) ou <strong>À partir de</strong> (écrans plus larges) et la largeur en pixels.</li></ol>
<p><strong>Tous les écrans</strong> montre tous les écrans côte à côte pour les vérifier d'un coup.</p>
<h2 id="style-the-hover-state">Styler l'état survol</h2>
<ol><li>Sélectionnez un bouton ou un lien.</li><li>Dans <strong>Styles</strong>, ouvrez le menu des états à côté du nom du calque (il affiche <strong>Normal</strong>) et choisissez <strong>Survol</strong>.</li><li>Changez les couleurs : le canevas montre l'allure survolée pendant le réglage.</li><li>Revenez à <strong>Normal</strong>. Pour adoucir le changement, ajoutez une <strong>Transition</strong> dans <strong>Effets</strong>.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/states.webp" alt="Le menu des états de Styles" width="590" height="920" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>États : survol, appui, focus, page en cours, et les états des calques autour.</figcaption></figure>
<h2 id="change-a-part-when-its-card-is-hovered">Changer une partie quand sa carte est survolée</h2>
<p>Sélectionnez la partie (la flèche d'une carte), ouvrez le menu des états et choisissez <strong>Survol de Carte</strong> : la partie change quand toute la carte est survolée.</p>
<h2 id="other-states">Autres états</h2>
<table><thead><tr><th>État</th><th>Quand</th></tr></thead><tbody><tr><td>Appui</td><td>Pendant le clic ou le toucher.</td></tr><tr><td>Sélectionné, Focus clavier</td><td>Champ ou bouton sélectionné ; atteint avec Tab.</td></tr><tr><td>Page actuelle</td><td>Le lien du menu vers la page affichée.</td></tr><tr><td>Actif</td><td>Un onglet, filtre ou interrupteur actif.</td></tr><tr><td>Ouvert</td><td>Un volet d'accordéon ouvert.</td></tr><tr><td>Avant le contenu, Après le contenu</td><td>Un trait, un point ou un guillemet ajouté autour du contenu.</td></tr></tbody></table>
<p>Les préréglages <strong>Effets</strong> › <strong>Survol</strong> et <strong>Appui</strong> remplissent ces états pour vous (voir <a href="/revel/manual/animations/">Animations</a>).</p>
