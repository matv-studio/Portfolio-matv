---
title: "Importer un site"
slug: "import"
chapter: "Importer"
chapter_start: true
summary: "Reprendre un site depuis un dossier, un lien, Git, Figma ou WordPress."
cover: "/media/manual/revel/fr/import.webp"
lead: "Reprendre un site existant : un dossier, un lien, un dépôt Git, Figma ou WordPress."
seo:
  title: "Importer un site — Manuel de Revel"
  description: "Reprendre un site existant : un dossier, un lien, un dépôt Git, Figma ou WordPress."
sections:
  - id: "into-an-open-site"
    title: "Dans un site ouvert"
related:
  - "home-screen"
  - "classes"
---
<figure class="manual-shot"><img src="/media/manual/revel/fr/import.webp" alt="La fenêtre Importer avec Dossier, Lien, Dépôt Git, Figma et WordPress" width="1200" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Accueil › Importer.</figcaption></figure>
<table><thead><tr><th>Depuis</th><th>Ce qui se passe</th></tr></thead><tbody><tr><td><strong>Dossier</strong></td><td>Des pages HTML (faites à la main, ou export du code de Webflow décompressé) ou un projet Eleventy. Chaque page garde son adresse ; l'en-tête et le pied communs vont dans un gabarit, les styles dans le panneau Styles. Webflow : ajoutez les fichiers CSV des collections ou un jeton de l'API pour reprendre les contenus du CMS.</td></tr><tr><td><strong>Lien</strong></td><td>L'adresse d'un site en ligne (Framer, Webflow ou autre). Revel lit ses pages et copie ses images, polices et styles ; les animations d'apparition deviennent des animations Revel.</td></tr><tr><td><strong>Dépôt Git</strong></td><td>L'adresse d'un dépôt, historique compris. Un site à construire (SvelteKit, Next, Astro, Hugo, Jekyll…) peut être construit par Revel ; les outils se téléchargent une fois.</td></tr><tr><td><strong>Figma</strong></td><td>Le lien du fichier et un jeton personnel ; chaque cadre choisi devient une page, le premier est l'accueil.</td></tr><tr><td><strong>WordPress</strong></td><td>Le fichier d'export (Outils › Exporter › Tout le contenu) : les articles deviennent une collection, les pages gardent leur adresse, les images sont copiées depuis le site.</td></tr></tbody></table>
<p>À la fin, la fenêtre montre ce qui a été repris et les points à vérifier, puis ouvre le site.</p>
<h2 id="into-an-open-site">Dans un site ouvert</h2>
<p><strong>Pages › Importer des pages…</strong> reprend des pages d'un autre site Revel ou de fichiers HTML ; <strong>Composants › Importer un composant…</strong> reprend des composants. Ce qu'ils utilisent suit (composants, styles, variables, images, polices) et rien n'est écrasé : une adresse prise reçoit <code>-2</code>, un composant ou un fichier identique est réutilisé. Depuis un site Revel, cochez une <strong>collection</strong> pour l'apporter avec ses contenus, ses champs et le modèle de ses pages. Une seule annulation défait tout l'import.</p>
