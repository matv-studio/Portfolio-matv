---
layout: "app--manual-revel"
app: "revel"
title: "Menus et liens"
slug: "revel-manual-navigation"
topic: "navigation"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Pages et navigation"
chapter_start: false
summary: ""
cover: ""
lead: "Construire la barre de navigation, faire un lien depuis n'importe quel élément, partager en-tête et pied de page."
seo:
  title: "Menus et liens — Manuel de Revel"
  description: "Construire la barre de navigation, faire un lien depuis n'importe quel élément, partager en-tête et pied de page."
sections:
  - id: "make-an-element-a-link"
    title: "Faire d'un élément un lien"
  - id: "add-a-navigation-bar"
    title: "Ajouter une barre de navigation"
  - id: "share-one-menu-between-header-and-footer"
    title: "Partager un menu entre en-tête et pied de page"
  - id: "share-a-header-and-footer-across-pages"
    title: "Partager en-tête et pied de page entre les pages"
  - id: "add-a-language-switcher"
    title: "Ajouter un sélecteur de langue"
  - id: "add-a-table-of-contents"
    title: "Ajouter un sommaire"
  - id: "redirect-an-old-address"
    title: "Rediriger une ancienne adresse"
related:
  - "revel-manual-pages"
  - "revel-manual-sitemap"
  - "revel-manual-text"
---
<h2 id="make-an-element-a-link">Faire d'un élément un lien</h2>
<ol><li>Sélectionnez un texte, un bouton, une image ou un bloc.</li><li>Dans <strong>Styles</strong>, sous <strong>Lien</strong>, choisissez la <strong>Sorte de lien</strong> : <strong>Page</strong>, <strong>Section</strong> (un élément de la page qui a un identifiant), <strong>Adresse</strong>, <strong>E-mail</strong>, <strong>Téléphone</strong> ou <strong>Fichier</strong>.</li><li>Choisissez la page, tapez l'adresse ou choisissez le fichier. <strong>Ouvrir dans un nouvel onglet</strong> si besoin.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Pour un lien vers une section d'une page, donnez d'abord à cette section un identifiant dans ses <strong>Paramètres avancés</strong> (<strong>Identifiant (id)</strong>), par exemple <code>contact</code>.</p></aside>
<p>Un lien au milieu d'une phrase se fait avec la barre de texte : voir <a href="/revel/manual/text/">Texte</a>.</p>
<h2 id="add-a-navigation-bar">Ajouter une barre de navigation</h2>
<ol><li>Sélectionnez le haut de la page, puis <strong>Insérer</strong> › <strong>Navigation</strong> › <strong>Navigation</strong>.</li><li>Dans <strong>Styles</strong>, tapez la <strong>Marque</strong> ou choisissez une image de <strong>Logo</strong>.</li><li>Sous <strong>Liens</strong> : <strong>Ajouter un lien</strong> › une page, <strong>Adresse web…</strong> ou <strong>Nouvelle page…</strong> (crée la page et la relie). Glissez les lignes pour réordonner ; clic droit sur une ligne pour la retirer.</li><li><strong>Menu replié</strong> règle à partir de quel écran les liens passent derrière le bouton de menu (Tablette, Téléphone, Petit téléphone, Toujours, Jamais).</li><li><strong>Montrer le menu</strong> l'ouvre sur le canevas pendant que vous le stylez.</li></ol>
<p>Le lien de la page affichée prend l'état <strong>Page actuelle</strong> : stylez-le dans Styles avec cet état (voir <a href="/revel/manual/screens-states/">Écrans et états</a>).</p>
<h2 id="share-one-menu-between-header-and-footer">Partager un menu entre en-tête et pied de page</h2>
<ol><li>Sélectionnez la liste de liens, puis dans <strong>Styles</strong> cliquez sur <strong>Créer un menu avec ces liens</strong>.</li><li>Sur une autre liste (pied de page, menu du téléphone), choisissez <strong>Relier à un menu</strong>.</li><li>Modifiez les liens une fois dans <strong>Paramètres</strong> › <strong>Navigation</strong> › <strong>Menus du site</strong> : chaque liste suit.</li></ol>
<h2 id="share-a-header-and-footer-across-pages">Partager en-tête et pied de page entre les pages</h2>
<ol><li><strong>Insérer</strong> › <strong>Navigation</strong> › <strong>En-tête</strong> (ou <strong>Pied de page</strong>). Si le site en a déjà un, il est sélectionné.</li><li>Ses calques indiquent <strong>Tout le site</strong> : ce que vous y changez change sur chaque page.</li><li>Pour le masquer sur une page, sélectionnez-le sur celle-ci et désactivez <strong>Montré sur cette page</strong> (<strong>Masquer l'en-tête</strong>).</li></ol>
<h2 id="add-a-language-switcher">Ajouter un sélecteur de langue</h2>
<p><strong>Insérer</strong> › <strong>Navigation</strong> › <strong>Sélecteur de langue</strong> : un lien par langue vers la même page. <strong>Afficher</strong> choisit le <strong>Nom de la langue</strong> ou le <strong>Code de la langue</strong>. Voir <a href="/revel/manual/localization/">Localisation</a>.</p>
<h2 id="add-a-table-of-contents">Ajouter un sommaire</h2>
<p><strong>Insérer</strong> › <strong>Navigation</strong> › <strong>Sommaire</strong> : un lien par titre de la page, la section lue mise en avant. Choisissez les niveaux de <strong>Titres</strong> et la <strong>Zone</strong> qu'il liste.</p>
<h2 id="redirect-an-old-address">Rediriger une ancienne adresse</h2>
<ol><li><strong>Paramètres</strong> › <strong>Navigation</strong> › <strong>Redirections</strong> › <strong>Ajouter une redirection</strong>.</li><li>Tapez l'<strong>Ancienne adresse</strong> (<code>/ancienne-page/</code>) et la <strong>Nouvelle adresse</strong>.</li></ol>
<p>Changer l'adresse d'une page ajoute une redirection d'elle-même. Les liens cassés se trouvent dans le <a href="/revel/manual/sitemap/">Plan du site</a>.</p>
