---
layout: "app--manual-revel"
app: "revel"
title: "Pages"
slug: "revel-manual-pages"
topic: "pages"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Pages et navigation"
chapter_start: true
summary: "Pages, menus, liens, en-tête et pied de page."
cover: "/media/manual/revel/fr/pages.webp"
lead: "Ajouter, renommer, ranger et régler les pages du site."
seo:
  title: "Pages — Manuel de Revel"
  description: "Ajouter, renommer, ranger et régler les pages du site."
sections:
  - id: "add-a-page"
    title: "Ajouter une page"
  - id: "open-a-page"
    title: "Ouvrir une page"
  - id: "rename-a-page-or-change-its-address"
    title: "Renommer une page ou changer son adresse"
  - id: "set-the-title-description-and-share-image"
    title: "Régler titre, description et image de partage"
  - id: "hide-a-page-from-search-engines"
    title: "Cacher une page aux moteurs de recherche"
  - id: "keep-a-page-unpublished"
    title: "Garder une page hors ligne"
  - id: "duplicate-copy-or-delete-a-page"
    title: "Dupliquer, copier ou supprimer une page"
  - id: "organize-pages-in-folders"
    title: "Ranger les pages dans des dossiers"
  - id: "give-a-page-its-own-theme-class-or-code"
    title: "Donner à une page son thème, sa classe ou son code"
  - id: "bring-pages-from-another-site"
    title: "Reprendre des pages d'un autre site"
related:
  - "revel-manual-navigation"
  - "revel-manual-sitemap"
  - "revel-manual-site-settings"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/pages.webp" alt="Le panneau Pages" width="644" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Le panneau Pages : pages du site, dossiers et pages de collection.</figcaption></figure>
<h2 id="add-a-page">Ajouter une page</h2>
<ol><li>Dans <strong>Pages</strong>, cliquez sur <strong>+</strong> (<strong>Nouvelle page</strong>) en bas du panneau, ou clic droit dans le vide du panneau › <strong>Nouvelle page</strong>.</li><li>Tapez son nom et appuyez sur <kbd>Entrée</kbd>. Son adresse est tirée du nom (« Nos projets » → <code>/nos-projets/</code>).</li><li>La nouvelle page s'ouvre avec l'en-tête et le pied de page du site ; ajoutez du contenu depuis <strong>Insérer</strong>.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Une page par contenu d'une collection (projets, articles) se fait par le CMS, pas ici : voir <a href="/revel/manual/lists/">Listes et pages des contenus</a>.</p></aside>
<h2 id="open-a-page">Ouvrir une page</h2>
<p>Cliquez dessus dans <strong>Pages</strong>. <kbd>Ctrl</kbd>+<kbd>K</kbd> trouve aussi une page par son nom.</p>
<h2 id="rename-a-page-or-change-its-address">Renommer une page ou changer son adresse</h2>
<ol><li>Survolez la page et cliquez sur son engrenage (<strong>Paramètres de la page</strong>), ou clic droit › <strong>Paramètres de la page</strong>.</li><li>Changez <strong>Nom de la page</strong> (affiché dans Revel) ou <strong>Adresse</strong> (minuscules, chiffres et tirets).</li><li>Pour l'adresse d'une page déjà publiée : laissez <strong>Rediriger l'ancienne adresse</strong> activé, pour que les liens et le référencement suivent.</li></ol>
<h2 id="set-the-title-description-and-share-image">Régler titre, description et image de partage</h2>
<ol><li>Ouvrez <strong>Paramètres de la page</strong>.</li><li>Sous <strong>Référencement</strong>, remplissez <strong>Titre dans les résultats de recherche</strong> et <strong>Description</strong> ; le compteur passe à l'orange au-delà de ce que Google affiche.</li><li>Choisissez une <strong>Image de partage (réseaux sociaux)</strong>, 1200 × 630 px ; vide, l'image par défaut du site sert.</li><li><strong>Aperçu dans les résultats de recherche</strong> montre le résultat.</li></ol>
<h2 id="hide-a-page-from-search-engines">Cacher une page aux moteurs de recherche</h2>
<p>Dans <strong>Paramètres de la page</strong>, désactivez <strong>Visible par les moteurs de recherche</strong> : la page reçoit une balise « noindex » et quitte le plan du site. Elle reste accessible par son adresse.</p>
<h2 id="keep-a-page-unpublished">Garder une page hors ligne</h2>
<p>Clic droit sur la page › <strong>Mettre en brouillon</strong> (ou <strong>Brouillon</strong> dans ses paramètres) : elle reste modifiable mais n'est pas publiée. <strong>Publier la page</strong> la remet. La page d'accueil est toujours publiée.</p>
<h2 id="duplicate-copy-or-delete-a-page">Dupliquer, copier ou supprimer une page</h2>
<ul><li>Clic droit › <strong>Dupliquer</strong> : une copie à côté, avec « copie » ajouté au nom et à l'adresse.</li><li>Clic droit › <strong>Copier</strong>, puis clic droit dans le panneau › <strong>Coller la page</strong>.</li><li>Clic droit › <strong>Supprimer</strong>. <kbd>Ctrl</kbd>+<kbd>Z</kbd> la rétablit. La page d'accueil ne peut pas être supprimée.</li></ul>
<h2 id="organize-pages-in-folders">Ranger les pages dans des dossiers</h2>
<ol><li>Cliquez sur le bouton dossier (<strong>Nouveau dossier</strong>) en bas de <strong>Pages</strong>, tapez un nom, <kbd>Entrée</kbd>.</li><li>Clic droit sur le dossier › <strong>Nouvelle page ici</strong> pour y créer une page ; <strong>Nouveau sous-dossier</strong> en imbrique un autre.</li><li>Glissez les pages pour les réordonner. Clic droit › <strong>Déplacer à la racine</strong> sort une page de son dossier.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Les dossiers ne servent qu'à ranger le panneau : ils ne changent pas les adresses.</p></aside>
<h2 id="give-a-page-its-own-theme-class-or-code">Donner à une page son thème, sa classe ou son code</h2>
<p>Dans <strong>Paramètres de la page</strong> : <strong>Thème</strong> (Celui du site, Clair, Sombre), <strong>Classe du corps de page</strong> pour une mise en page particulière, et <strong>Code personnalisé</strong> ajouté à cette page seulement.</p>
<h2 id="bring-pages-from-another-site">Reprendre des pages d'un autre site</h2>
<p>Le bouton d'import en bas de <strong>Pages</strong> (<strong>Importer des pages…</strong>) : voir <a href="/revel/manual/import/">Importer un site</a>.</p>
