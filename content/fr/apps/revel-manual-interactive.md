---
layout: "app--manual-revel"
app: "revel"
title: "Éléments interactifs"
slug: "revel-manual-interactive"
topic: "interactive"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Diaporamas, onglets, accordéons, défilements, défilement de côté, zones de glisser et autres outils."
seo:
  title: "Éléments interactifs — Manuel de Revel"
  description: "Diaporamas, onglets, accordéons, défilements, défilement de côté, zones de glisser et autres outils."
sections:
  - id: "add-a-slideshow"
    title: "Ajouter un diaporama"
  - id: "add-tabs"
    title: "Ajouter des onglets"
  - id: "add-an-accordion-faq"
    title: "Ajouter un accordéon (FAQ)"
  - id: "add-a-ticker-logos-words-that-scroll"
    title: "Ajouter un défilement (logos, mots qui défilent)"
  - id: "make-items-move-sideways-while-scrolling"
    title: "Faire défiler des éléments de côté"
  - id: "let-visitors-drag-and-throw-items"
    title: "Laisser les visiteurs glisser et lancer des éléments"
  - id: "ask-for-cookie-consent"
    title: "Demander le consentement aux cookies"
  - id: "let-visitors-switch-light-and-dark"
    title: "Laisser les visiteurs passer en clair ou sombre"
  - id: "show-the-time-the-date-or-the-year"
    title: "Afficher l'heure, la date ou l'année"
  - id: "other-tools"
    title: "Autres outils"
related:
  - "revel-manual-scroll-drag"
  - "revel-manual-interactions"
  - "revel-manual-insert"
---
<p>Ces outils sont des éléments complets : réglez-les dans <strong>Styles</strong> quand ils sont sélectionnés ; Revel écrit le petit script qui les fait marcher sur le site publié.</p>
<h2 id="add-a-slideshow">Ajouter un diaporama</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Diaporama</strong>.</li><li>Choisissez sa sorte : <strong>Images</strong> (une image par diapositive), <strong>Contenu</strong> (diapositives libres avec texte et boutons) ou <strong>Mosaïque</strong> (une grille dont la dernière tuile montre le reste).</li><li><strong>Ajouter une image</strong>, glissez les lignes pour réordonner, clic droit pour remplacer ou retirer. <strong>Source</strong> peut aussi lire les images d'un champ du CMS.</li><li>Réglez <strong>Visibles</strong> (1,3 : la diapositive suivante dépasse), <strong>Écart</strong>, <strong>Proportions</strong>, puis les <strong>Commandes</strong> (Flèches, Compteur, Points), <strong>Lecture auto</strong> et <strong>Boucle</strong>.</li></ol>
<h2 id="add-tabs">Ajouter des onglets</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Onglets</strong>.</li><li><strong>Ajouter un onglet</strong> : un bouton d'onglet et son panneau s'ajoutent ; remplissez le panneau.</li><li><strong>Au départ</strong> choisit l'onglet montré d'abord ; <strong>Au survol</strong> change d'onglet au survol plutôt qu'à l'appui.</li><li>Stylez l'onglet choisi avec l'état <strong>Actif</strong> (voir <a href="/revel/manual/screens-states/">Écrans et états</a>).</li></ol>
<h2 id="add-an-accordion-faq">Ajouter un accordéon (FAQ)</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Accordéon</strong>.</li><li><strong>Ajouter un volet</strong> pour chaque question ; tapez la question et la réponse.</li><li><strong>Au départ</strong> ouvre un panneau au chargement ; <strong>Un seul ouvert à la fois</strong> ferme les autres ; <strong>Icône</strong> et <strong>Côté</strong> règlent l'icône d'ouverture.</li></ol>
<p>Choisir un panneau fermé l'ouvre sur le canevas pendant que vous le modifiez, sans changer le site.</p>
<h2 id="add-a-ticker-logos-words-that-scroll">Ajouter un défilement (logos, mots qui défilent)</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Défilement</strong>.</li><li>Ajoutez des éléments : <strong>Texte</strong>, <strong>Image</strong> ou <strong>Icône</strong> ; tapez les textes sur place.</li><li><strong>Vitesse</strong>, <strong>Direction</strong>, <strong>Bords estompés</strong> et <strong>Pause au survol</strong> ; un <strong>Séparateur</strong> (texte ou icône) se place entre les éléments.</li><li><strong>Modifier les éléments</strong> style tous les éléments d'un coup.</li></ol>
<h2 id="make-items-move-sideways-while-scrolling">Faire défiler des éléments de côté</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Défilement de côté</strong>, puis mettez-y vos cartes.</li><li>Réglez <strong>Direction</strong>, <strong>Longueur</strong> (combien de défilement il faut), <strong>Épinglé à</strong>, <strong>Lissage</strong> et <strong>Arrêt sur les éléments</strong>.</li><li><strong>Sur téléphone</strong> : <strong>Même</strong>, <strong>Balayage</strong> ou <strong>Empilés</strong>.</li></ol>
<h2 id="let-visitors-drag-and-throw-items">Laisser les visiteurs glisser et lancer des éléments</h2>
<p><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Zone de glisser</strong> : chaque élément dedans se glisse. Réglez-les tous d'un coup (direction, élan, collisions, <strong>Mettre devant</strong>, <strong>Inclinaison au hasard</strong>) ; un élément change ses propres réglages dans <strong>Effets</strong> › <strong>Glisser</strong>. Voir <a href="/revel/manual/scroll-drag/">Défilement et glisser</a>.</p>
<h2 id="ask-for-cookie-consent">Demander le consentement aux cookies</h2>
<ol><li><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Bandeau cookies</strong>.</li><li>Collez votre identifiant de mesure <strong>Google Analytics 4</strong> (G-…) : il ne se charge qu'après <strong>Accepter</strong>.</li></ol>
<h2 id="let-visitors-switch-light-and-dark">Laisser les visiteurs passer en clair ou sombre</h2>
<p><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Bouton de thème</strong>. <strong>Allure</strong> : <strong>Bouton</strong>, <strong>Menu</strong> ou <strong>Icônes</strong> ; <strong>Thèmes</strong> liste les thèmes proposés ; <strong>Mémoriser</strong> garde le choix du visiteur. Voir <a href="/revel/manual/colors-fonts/">Couleurs, thèmes et polices</a>.</p>
<h2 id="show-the-time-the-date-or-the-year">Afficher l'heure, la date ou l'année</h2>
<p><strong>Insérer</strong> › <strong>Interactifs</strong> › <strong>Horloge</strong>. <strong>Affiche</strong> : Heure, Date, Les deux ou <strong>Année</strong> (pour « © 2026 », toujours à jour). Puis secondes, format 12 heures, <strong>Fuseau horaire</strong> (celui du visiteur ou d'une ville) et <strong>Langue</strong>.</p>
<h2 id="other-tools">Autres outils</h2>
<ul><li><strong>Toile de pixels</strong> : des pixels dessinés sous le pointeur, en <strong>Traînée</strong> qui s'efface ou en <strong>Dessin</strong> qui reste.</li><li><strong>Barre de progression</strong> (Navigation) : se remplit à mesure que la page, ou sa colonne, défile.</li><li><strong>Filtres</strong> (CMS) : des boutons qui filtrent une liste ; voir <a href="/revel/manual/lists/">Listes et pages des contenus</a>.</li></ul>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Eyecandy Demo utilise chacun de ces outils : ouvrez-le pour les voir réglés.</p></aside>
