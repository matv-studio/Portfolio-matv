---
layout: "app--manual-revel"
app: "revel"
title: "Introduction"
slug: "revel-manual-introduction"
topic: "introduction"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Prise en main"
chapter_start: true
summary: "Ce qu'est Revel, l'installer, le premier site, se repérer."
cover: "/media/manual/revel/fr/editor.webp"
lead: "Ce qu'est Revel, de quoi est fait un site, et la façon de travailler."
seo:
  title: "Introduction — Manuel de Revel"
  description: "Ce qu'est Revel, de quoi est fait un site, et la façon de travailler."
sections:
  - id: "how-a-site-is-stored"
    title: "Comment un site est enregistré"
  - id: "the-way-of-working"
    title: "La façon de travailler"
  - id: "finding-help-in-revel"
    title: "Trouver de l'aide dans Revel"
related:
  - "revel-manual-install"
  - "revel-manual-first-site"
  - "revel-manual-editor"
---
<p>Revel construit de vrais sites sur la page elle-même, comme Webflow ou Framer : vous placez des éléments, réglez leur apparence dans des panneaux, puis publiez. Il fonctionne sur votre ordinateur, sans compte ni abonnement, et le site publié est du HTML, du CSS et quelques petits scripts.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/editor.webp" alt="L&#x27;éditeur de Revel : pages et calques à gauche, la page au centre, le panneau Styles à droite" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>L'éditeur sur Eyecandy Demo, le site de démonstration créé à la première installation.</figcaption></figure>
<h2 id="how-a-site-is-stored">Comment un site est enregistré</h2>
<p>Un site est un dossier. Il contient <code>site.revel.json</code> (pages, styles, composants, paramètres), un dossier <code>content</code> avec un fichier Markdown par contenu du CMS, et un dossier <code>media</code> avec vos images, vidéos et polices. Revel enregistre chaque modification de lui-même.</p>
<ul><li><strong>Sauvegarder un site</strong> : copiez son dossier. <strong>Le déplacer</strong> : déplacez le dossier, puis ouvrez-le avec <strong>Ouvrir un site</strong>.</li><li><strong>Garder son historique</strong> : enregistrez des versions dans Paramètres › <strong>Versions</strong> (voir <a href="/revel/manual/versions/">Annuler et versions</a>).</li></ul>
<h2 id="the-way-of-working">La façon de travailler</h2>
<ol><li><strong>Créer ou reprendre un site</strong> : un modèle, une page vide ou un import. Voir <a href="/revel/manual/home-screen/">Accueil</a> et <a href="/revel/manual/import/">Importer un site</a>.</li><li><strong>Construire les pages</strong> : ajoutez des pages, insérez des éléments, écrivez les textes. Voir <a href="/revel/manual/pages/">Pages</a> et <a href="/revel/manual/insert/">Insérer des éléments</a>.</li><li><strong>Régler l'apparence</strong>, écran par écran. Voir <a href="/revel/manual/styles-panel/">Le panneau Styles</a> et <a href="/revel/manual/screens-states/">Écrans et états</a>.</li><li><strong>Ajouter mouvement et contenus</strong> : animations, CMS, autres langues.</li><li><strong>Publier</strong> : aperçu, puis envoi du site chez votre hébergeur. Voir <a href="/revel/manual/publish/">Publier le site</a>.</li></ol>
<h2 id="finding-help-in-revel">Trouver de l'aide dans Revel</h2>
<ul><li>Survolez un réglage : son info-bulle dit ce qu'il fait.</li><li>Appuyez sur <kbd>Ctrl</kbd>+<kbd>K</kbd> (⌘K sur Mac) et tapez ce que vous voulez faire : chaque commande, page et calque y figure.</li><li>Le bouton <strong>?</strong> de la barre de l'éditeur ouvre <strong>Aide et raccourcis</strong>.</li></ul>
