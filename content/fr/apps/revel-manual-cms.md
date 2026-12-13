---
layout: "app--manual-revel"
app: "revel"
title: "Collections et contenus"
slug: "revel-manual-cms"
topic: "cms"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Contenus"
chapter_start: true
summary: "Collections du CMS, listes, pages des contenus et langues."
cover: "/media/manual/revel/fr/view-cms.webp"
lead: "Créer des collections (projets, articles, produits), leurs champs et leurs contenus."
seo:
  title: "Collections et contenus — Manuel de Revel"
  description: "Créer des collections (projets, articles, produits), leurs champs et leurs contenus."
sections:
  - id: "create-a-collection"
    title: "Créer une collection"
  - id: "add-fields"
    title: "Ajouter des champs"
  - id: "add-an-item"
    title: "Ajouter un contenu"
  - id: "hide-an-item-without-deleting-it"
    title: "Cacher un contenu sans le supprimer"
  - id: "choose-the-tables-columns"
    title: "Choisir les colonnes du tableau"
  - id: "fill-a-collection-from-an-rss-feed"
    title: "Remplir une collection depuis un flux RSS"
  - id: "edit-the-content-online-with-pages-cms"
    title: "Modifier les contenus en ligne avec Pages CMS"
related:
  - "revel-manual-lists"
  - "revel-manual-localization"
---
<p>Le CMS sert au contenu fait de plusieurs éléments de même forme, chacun avec sa page : projets, articles, événements, produits. Chaque contenu est un fichier Markdown du site.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/view-cms.webp" alt="La vue CMS" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>CMS : collections à gauche, contenus dans un tableau, le contenu ouvert à droite.</figcaption></figure>
<h2 id="create-a-collection">Créer une collection</h2>
<ol><li>Cliquez sur <strong>CMS</strong> en haut, puis <strong>Nouvelle collection</strong>.</li><li>Tapez le <strong>Nom de la collection</strong> (Projets) et gardez <strong>Nouveau dossier</strong> pour son <strong>Dossier des contenus</strong>.</li></ol>
<h2 id="add-fields">Ajouter des champs</h2>
<ol><li>Sélectionnez la collection, cliquez sur <strong>Champs</strong>, puis <strong>Nouveau champ</strong>.</li><li>Choisissez le type : Texte, Texte long, Texte riche, Image, Fichier, Date, Oui / non, Nombre, Choix, Référence (à une autre collection), Galerie, Couleur, Lien ; <strong>Avancé</strong> contient Code, Groupe de champs et Blocs.</li><li>Donnez-lui un <strong>Libellé</strong> ; cochez <strong>Obligatoire</strong>, <strong>Plusieurs valeurs</strong> ou <strong>Colonne du tableau</strong> selon le besoin.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/fr/cms-fields.webp" alt="Les champs d&#x27;une collection" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Champs : la forme de chaque contenu, partagée avec Pages CMS.</figcaption></figure>
<p>Glissez les champs pour les réordonner. <strong>Titre du contenu</strong> choisit le champ qui nomme chaque contenu. Retirer un champ garde les valeurs déjà saisies.</p>
<h2 id="add-an-item">Ajouter un contenu</h2>
<ol><li>Cliquez sur <strong>Nouveau contenu</strong>, tapez son <strong>Titre</strong> et son <strong>Adresse de la page</strong> (minuscules et tirets ; ne la changez plus après publication), <strong>Créer</strong>.</li><li>Remplissez les champs à droite. Le <strong>Texte</strong> en bas est son corps, modifié avec la barre de mise en forme (titres, gras, listes, liens).</li></ol>
<h2 id="hide-an-item-without-deleting-it">Cacher un contenu sans le supprimer</h2>
<ul><li><strong>Brouillon</strong> : le contenu n'est pas publié mais reste dans le CMS et l'éditeur.</li><li><strong>Archiver</strong> : retiré du site à la prochaine publication, gardé ici ; <strong>Désarchiver</strong> le remet.</li></ul>
<h2 id="choose-the-tables-columns">Choisir les colonnes du tableau</h2>
<p><strong>Colonnes du tableau</strong> : montrez, cachez et déplacez les colonnes ; tirez le bord d'une colonne pour sa largeur.</p>
<h2 id="fill-a-collection-from-an-rss-feed">Remplir une collection depuis un flux RSS</h2>
<p><strong>Flux</strong> › <strong>Ajouter un flux</strong>, collez l'<strong>Adresse du flux</strong>, <strong>Récupérer</strong> : les articles arrivent comme contenus, récupérés à nouveau quand vous le demandez.</p>
<h2 id="edit-the-content-online-with-pages-cms">Modifier les contenus en ligne avec Pages CMS</h2>
<ol><li>Envoyez le site sur GitHub (<a href="/revel/manual/teamwork/">Travailler à plusieurs</a>, <strong>Dépôt en ligne</strong>).</li><li>Ouvrez <a href="https://pagescms.org" target="_blank" rel="noopener">Pages CMS</a> et connectez-vous avec GitHub : les collections y sont, telles que Revel les décrit dans <code>.pages.yml</code>.</li><li>De retour dans Revel, <strong>Synchroniser</strong> ramène les changements.</li></ol>
