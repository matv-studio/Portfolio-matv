---
layout: "app--manual-revel"
app: "revel"
title: "Actions et fenêtres"
slug: "revel-manual-interactions"
topic: "interactions"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Mouvement"
chapter_start: false
summary: ""
cover: ""
lead: "Ouvrir menus et fenêtres, montrer ou cacher des éléments, jouer des sons : un déclencheur qui agit sur une cible."
seo:
  title: "Actions et fenêtres — Manuel de Revel"
  description: "Ouvrir menus et fenêtres, montrer ou cacher des éléments, jouer des sons : un déclencheur qui agit sur une cible."
sections:
  - id: "add-an-action"
    title: "Ajouter une action"
  - id: "open-a-window-or-a-menu-over-the-page"
    title: "Ouvrir une fenêtre ou un menu par-dessus la page"
  - id: "other-actions"
    title: "Autres actions"
  - id: "highlight-the-link-of-the-section-being-read"
    title: "Mettre en avant le lien de la section lue"
related:
  - "revel-manual-animations"
  - "revel-manual-interactive"
  - "revel-manual-navigation"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/fx-actions.webp" alt="Les actions du panneau Effets" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effets › Actions : déclencheur, action et cible.</figcaption></figure>
<h2 id="add-an-action">Ajouter une action</h2>
<ol><li>Sélectionnez l'élément qui la déclenche (un bouton).</li><li><strong>Effets</strong> › <strong>Actions</strong> › <strong>Ajouter une action</strong>.</li><li><strong>Déclencheur</strong> : <strong>À l'appui</strong>, <strong>Au survol</strong>, <strong>Au défilement</strong> (après un nombre de pixels), <strong>À l'écran</strong> ou <strong>Au chargement</strong>.</li><li><strong>Action</strong>, puis <strong>Cible</strong> : <strong>Cet élément</strong>, <strong>Élément parent</strong>, <strong>Élément suivant</strong>, <strong>Toute la page</strong>, un élément par son identifiant, une classe, ou <strong>« … » qui le contient</strong> : l'élément d'une classe autour de lui (chaque carte d'une liste agit pour elle-même).</li></ol>
<h2 id="open-a-window-or-a-menu-over-the-page">Ouvrir une fenêtre ou un menu par-dessus la page</h2>
<ol><li>Construisez la fenêtre (ou le menu) n'importe où sur la page, puis masquez-la (<strong>Disposition</strong> › <strong>Masqué</strong>).</li><li>Sur le bouton : <strong>Ajouter une action</strong>, <strong>À l'appui</strong>, <strong>Ouvrir en surimpression</strong>, ciblez la fenêtre.</li><li><strong>Position</strong> : <strong>Centre</strong> (fenêtre, formulaire) ou <strong>À côté</strong> (menu, info-bulle) ; puis <strong>Fond</strong>, <strong>Animation</strong>, <strong>Fermer par un clic à côté</strong> et <strong>Figer la page</strong>.</li><li>Dans la fenêtre, donnez à un bouton × l'action <strong>Fermer la surimpression</strong>. <kbd>Échap</kbd> la ferme toujours.</li></ol>
<p><strong>Texte une fois ouvert</strong> et <strong>Icône une fois ouvert</strong> changent le bouton tant que la surimpression est ouverte (Menu → Fermer, ☰ → ✕).</p>
<h2 id="other-actions">Autres actions</h2>
<table><thead><tr><th>Action</th><th>Ce qu'elle fait</th></tr></thead><tbody><tr><td>Montrer ou cacher, Montrer, Cacher</td><td>La cible apparaît ou disparaît.</td></tr><tr><td>Ajouter une classe</td><td>Change l'allure de la cible (en-tête rendu opaque après défilement).</td></tr><tr><td>Fermer pour de bon</td><td>La cache et ne la remontre plus à ce visiteur (un bandeau).</td></tr><tr><td>Lire ou mettre en pause</td><td>Une vidéo.</td></tr><tr><td>Copier l'adresse de la page</td><td><strong>Texte copié</strong> (« Lien copié ») remplace un instant le texte du bouton.</td></tr><tr><td>Partager la page</td><td>LinkedIn, X, Facebook, WhatsApp, E-mail ou le partage de l'appareil.</td></tr><tr><td>Afficher plus d'une liste</td><td>Les éléments suivants d'une liste du CMS.</td></tr><tr><td>Un enfant au hasard</td><td>Montre un seul enfant au hasard (une citation).</td></tr><tr><td>Jouer un son, Lancer la musique</td><td>Sons et musique, coupés par un interrupteur « Sons » ou « Musique ».</td></tr><tr><td>Agrandir le média, Ouvrir le fichier du média</td><td>Comme dans <strong>Au clic</strong> (<a href="/revel/manual/images/">Images</a>).</td></tr></tbody></table>
<h2 id="highlight-the-link-of-the-section-being-read">Mettre en avant le lien de la section lue</h2>
<p>Sélectionnez le bloc de liens vers les sections de la page, activez <strong>Suit la section visible</strong> : le lien de la section à l'écran prend l'état <strong>Actif</strong>. La liste « Sur cette page » de ce manuel fonctionne ainsi.</p>
