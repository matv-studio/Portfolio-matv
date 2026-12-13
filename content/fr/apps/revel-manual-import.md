---
layout: "app--manual-revel"
app: "revel"
title: "Importer un site"
slug: "revel-manual-import"
topic: "import"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Plus"
chapter_start: true
summary: "Import, assistants IA, réglages de Revel et réponses."
cover: "/media/manual/revel/fr/import.webp"
lead: "Amener dans Revel un site fait ailleurs, ou des pages et composants d'un autre site."
seo:
  title: "Importer un site — Manuel de Revel"
  description: "Amener dans Revel un site fait ailleurs, ou des pages et composants d'un autre site."
sections:
  - id: "import-a-live-site-framer-webflow"
    title: "Importer un site en ligne (Framer, Webflow…)"
  - id: "import-a-folder-html-pages-webflow-export"
    title: "Importer un dossier (pages HTML, export Webflow)"
  - id: "import-a-git-repository"
    title: "Importer un dépôt Git"
  - id: "import-from-figma"
    title: "Importer depuis Figma"
  - id: "import-from-wordpress"
    title: "Importer depuis WordPress"
  - id: "bring-pages-or-components-into-an-open-site"
    title: "Amener pages ou composants dans un site ouvert"
related:
  - "revel-manual-home-screen"
  - "revel-manual-components"
  - "revel-manual-pages"
---
<figure class="manual-shot"><img src="/media/manual/revel/fr/import.webp" alt="La fenêtre Importer" width="1200" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Importer : Dossier, Lien, Dépôt Git, Figma ou WordPress.</figcaption></figure>
<h2 id="import-a-live-site-framer-webflow">Importer un site en ligne (Framer, Webflow…)</h2>
<ol><li>Sur l'accueil, <strong>Importer</strong> › <strong>Lien</strong>.</li><li>Collez l'<strong>Adresse du site</strong> (sa page d'accueil), puis <strong>Importer</strong>.</li><li>Revel lit les pages, copie images, polices et styles, et transforme les animations d'apparition en animations Revel. À la fin, il liste les <strong>Points à vérifier</strong> ; <strong>Ouvrir dans l'éditeur</strong>.</li></ol>
<h2 id="import-a-folder-html-pages-webflow-export">Importer un dossier (pages HTML, export Webflow)</h2>
<ol><li><strong>Importer</strong> › <strong>Dossier</strong> › <strong>Choisir…</strong> le dossier.</li><li>Pour un export Webflow, ajoutez les <strong>Fichiers CSV</strong> des collections (Webflow › CMS › collection › Export), ou utilisez <strong>API Webflow</strong> avec un jeton.</li><li><strong>Importer</strong>.</li></ol>
<h2 id="import-a-git-repository">Importer un dépôt Git</h2>
<ol><li><strong>Importer</strong> › <strong>Dépôt Git</strong>, collez l'<strong>Adresse du dépôt</strong>.</li><li>Un site à construire (SvelteKit, Astro, Next, Hugo, Jekyll) : <strong>Construire avec Revel</strong> (ses outils sont téléchargés une fois), ou <strong>Importer le site publié · …</strong>.</li></ol>
<h2 id="import-from-figma">Importer depuis Figma</h2>
<ol><li><strong>Importer</strong> › <strong>Figma</strong> : collez l'<strong>Adresse du fichier</strong> (Figma › Share › Copy link).</li><li>Collez un <strong>Jeton Figma</strong> (Figma › Settings › Security › Personal access tokens), <strong>Lire le fichier</strong>.</li><li>Cochez les <strong>Cadres</strong> : chacun devient une page, le premier la page d'accueil. <strong>Importer</strong>.</li></ol>
<h2 id="import-from-wordpress">Importer depuis WordPress</h2>
<p>Dans WordPress, Outils › Exporter › Tout le contenu. Dans Revel, <strong>Importer</strong> › <strong>WordPress</strong>, choisissez le <strong>Fichier d'export</strong>, gardez <strong>Télécharger les images</strong>, <strong>Importer</strong> : les articles deviennent une collection, les pages gardent leur adresse.</p>
<h2 id="bring-pages-or-components-into-an-open-site">Amener pages ou composants dans un site ouvert</h2>
<ol><li><strong>Pages</strong> › <strong>Importer des pages…</strong> (ou <strong>Composants</strong> › <strong>Importer un composant…</strong>).</li><li>Choisissez la source (<strong>Site Revel</strong>, <strong>Fichier HTML</strong>, <strong>Fichier de composant</strong>) et cochez ce qu'il faut amener ; un site Revel liste aussi ses <strong>Collections</strong>.</li><li>Gardez <strong>Apporter ce que ces pages utilisent</strong> : composants, styles, médias et polices suivent. Rien de votre site n'est écrasé, et une seule annulation défait tout l'import.</li></ol>
