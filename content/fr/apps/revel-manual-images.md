---
layout: "app--manual-revel"
app: "revel"
title: "Images, vidéo et icônes"
slug: "revel-manual-images"
topic: "images"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Ajouter et gérer les médias, recadrer, lire des vidéos, montrer modèles 3D et icônes, agrandir au clic."
seo:
  title: "Images, vidéo et icônes — Manuel de Revel"
  description: "Ajouter et gérer les médias, recadrer, lire des vidéos, montrer modèles 3D et icônes, agrandir au clic."
sections:
  - id: "add-an-image"
    title: "Ajouter une image"
  - id: "crop-or-frame-an-image"
    title: "Recadrer une image"
  - id: "manage-your-media"
    title: "Gérer vos médias"
  - id: "add-a-video"
    title: "Ajouter une vidéo"
  - id: "add-a-lottie-animation-or-a-3d-model"
    title: "Ajouter une animation Lottie ou un modèle 3D"
  - id: "add-an-icon"
    title: "Ajouter une icône"
  - id: "enlarge-an-image-on-click"
    title: "Agrandir une image au clic"
  - id: "reveal-a-second-image-on-hover"
    title: "Révéler une seconde image au survol"
related:
  - "revel-manual-interactive"
  - "revel-manual-lists"
  - "revel-manual-styles-panel"
---
<h2 id="add-an-image">Ajouter une image</h2>
<ol><li><strong>Insérer</strong> › <strong>Médias</strong> › <strong>Image</strong>.</li><li>Dans <strong>Styles</strong>, cliquez sur la vignette de l'image, puis choisissez une image dans <strong>Choisir une image</strong>, ou <strong>Importer des médias</strong> pour ajouter des fichiers de votre ordinateur.</li><li>Écrivez le <strong>Texte alternatif</strong> : ce que montre l'image, lu à qui ne peut pas la voir et montré en légende quand l'image est agrandie.</li></ol>
<p>Glisser une image depuis <strong>Médias</strong> sur la page l'ajoute aussi.</p>
<h2 id="crop-or-frame-an-image">Recadrer une image</h2>
<ol><li>Double-cliquez sur la vignette de l'image dans <strong>Styles</strong> (<strong>Recadrer l’image</strong>).</li><li>Glissez pour placer l'image, molette pour zoomer, ou réglez <strong>Zoom</strong> et <strong>Point de cadrage</strong> ; <strong>Appliquer</strong>. Le fichier n'est pas modifié.</li></ol>
<p><strong>Taille</strong> › <strong>Proportions</strong> (Carré, Large…) et <strong>Ajustement</strong> (Remplir, Adapter) façonnent le cadre sur chaque écran.</p>
<h2 id="manage-your-media">Gérer vos médias</h2>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/media.webp" alt="Le panneau Médias" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Ressources › Médias : les fichiers du site, par dossier.</figcaption></figure>
<ul><li><strong>Importer</strong> : déposez des fichiers sur le panneau, clic droit › <strong>Importer des fichiers…</strong>, ou <strong>Coller depuis le presse-papiers</strong>.</li><li><strong>Ranger</strong> : clic droit › <strong>Nouveau dossier</strong>, puis glissez les fichiers dedans.</li><li><strong>Remplacer un fichier partout</strong> : ouvrez ses <strong>Détails</strong> › <strong>Remplacer</strong> : chaque page qui l'utilise suit.</li><li><strong>Trouver les fichiers inutilisés</strong> : clic droit › <strong>Inutilisés seulement</strong>, puis <strong>Supprimer</strong>. Les fichiers supprimés vont dans le dossier <code>.revel/corbeille</code> du site, d'où ils se récupèrent.</li></ul>
<p>Revel publie des versions légères de chaque image (AVIF, WebP, plusieurs tailles). Pour une image qui doit garder sa qualité exacte, activez <strong>Ne pas optimiser</strong> dans ses détails.</p>
<h2 id="add-a-video">Ajouter une vidéo</h2>
<ol><li><strong>Insérer</strong> › <strong>Médias</strong> › <strong>Vidéo</strong>.</li><li>En haut de Styles, choisissez la <strong>Fonction</strong> : <strong>Vidéo</strong> (un fichier lu dans la page), <strong>Lecteur</strong> (YouTube, Vimeo ou une vidéo du site lancée en appuyant sur une image de couverture) ou <strong>Survol</strong> (la vidéo de l'élément survolé d'une liste).</li><li>Choisissez le fichier ou collez l'adresse, puis l'<strong>Image d'attente</strong>, <strong>Lecture automatique (sans le son)</strong>, <strong>Boucle</strong> et <strong>Commandes de lecture</strong>.</li></ol>
<p>Avec <strong>Lecteur</strong>, <strong>Style</strong> choisit l'allure des commandes : <strong>Natif</strong>, <strong>Minimal</strong> ou <strong>Cinéma</strong> ; <strong>Avancé</strong> règle la couleur d'accent, les boutons montrés et quand ils se cachent.</p>
<h2 id="add-a-lottie-animation-or-a-3d-model">Ajouter une animation Lottie ou un modèle 3D</h2>
<ul><li><strong>Insérer</strong> › <strong>Médias</strong> › <strong>Lottie</strong> : choisissez le fichier <code>.json</code> ou <code>.lottie</code>, puis <strong>Lecture</strong> (À l'écran, Au survol, À l'appui, Au défilement), <strong>Vitesse</strong> et <strong>Boucle</strong>.</li><li><strong>Insérer</strong> › <strong>Médias</strong> › <strong>Modèle 3D</strong> : choisissez un fichier GLB ou glTF (ou une scène Marmoset <code>.mview</code>). Tournez le modèle dans le canevas, puis <strong>Prendre la vue</strong> ; réglez <strong>Le visiteur peut tourner</strong>, <strong>Rotation automatique</strong>, <strong>Éclairage</strong> et les <strong>Boutons</strong> montrés.</li></ul>
<h2 id="add-an-icon">Ajouter une icône</h2>
<ol><li><strong>Insérer</strong> › <strong>Médias</strong> › <strong>Icône</strong>.</li><li>Dans <strong>Styles</strong>, choisissez la <strong>Bibliothèque</strong> (Revel, Lucide ou une que vous avez ajoutée), puis <strong>Chercher une icône</strong> et cliquez sur l'une d'elles. Elle prend la couleur du texte.</li></ol>
<p>Vos propres fichiers SVG : <strong>Importer des icônes SVG</strong>. D'autres bibliothèques (Tabler, Phosphor, Heroicons…) : Réglages de Revel › <strong>Bibliothèques d'icônes</strong>.</p>
<h2 id="enlarge-an-image-on-click">Agrandir une image au clic</h2>
<ol><li>Sélectionnez l'image (ou la vidéo). Dans <strong>Styles</strong>, ouvrez <strong>Au clic</strong> et choisissez <strong>Agrandir</strong>.</li><li><strong>Ouverture</strong> : <strong>Zoom</strong> (grandit depuis sa place), <strong>Fondu</strong> ou <strong>Aucune</strong> ; choisissez la couleur du fond.</li><li><strong>Parcourir</strong> › <strong>Galerie</strong> permet aux visiteurs de passer aux autres médias agrandis de la section ; ajoutez la <strong>Légende</strong> et le <strong>Compteur</strong> (« 3 / 9 »).</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/image-onclick.webp" alt="Réglages Au clic d&#x27;une image" width="590" height="1400" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Styles › Au clic.</figcaption></figure>
<p><strong>Ouvrir le fichier</strong> l'ouvre en grand dans un nouvel onglet ; <strong>Lien</strong> le met dans un lien.</p>
<h2 id="reveal-a-second-image-on-hover">Révéler une seconde image au survol</h2>
<ol><li>Sélectionnez une image et réglez sa <strong>Fonction</strong> sur <strong>Révélation</strong>.</li><li>Choisissez l'<strong>Image de dessous</strong> et l'<strong>Image révélée</strong>.</li><li><strong>Révélation</strong> : <strong>Fondu</strong> (en entier), <strong>Volet</strong> (jusqu'au pointeur) ou <strong>Halo</strong> (autour du pointeur).</li></ol>
