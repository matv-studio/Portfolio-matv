---
layout: "app--manual-revel"
app: "revel"
title: "Classes (avancé)"
slug: "revel-manual-classes"
topic: "classes"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Apparence"
chapter_start: false
summary: ""
cover: ""
lead: "Styler plusieurs éléments ensemble avec des classes partagées, comme dans Webflow."
seo:
  title: "Classes (avancé) — Manuel de Revel"
  description: "Styler plusieurs éléments ensemble avec des classes partagées, comme dans Webflow."
sections:
  - id: "turn-classes-on"
    title: "Activer les classes"
  - id: "give-an-element-a-class"
    title: "Donner une classe à un élément"
  - id: "manage-classes"
    title: "Gérer les classes"
  - id: "fix-a-value-that-does-not-apply"
    title: "Corriger une valeur qui ne s'applique pas"
  - id: "switch-between-classes-and-per-layer-styles"
    title: "Passer des classes aux styles par calque"
related:
  - "revel-manual-styles-panel"
  - "revel-manual-app-settings"
---
<p>Par défaut, Revel style chaque calque à part. Avec les classes, chaque élément qui a la même classe change en même temps.</p>
<h2 id="turn-classes-on">Activer les classes</h2>
<p>Réglages de Revel (engrenage) › <strong>Éditeur</strong> › <strong>Classes</strong> : le champ de classe apparaît en haut de <strong>Styles</strong>, avec un panneau <strong>Classes</strong>.</p>
<h2 id="give-an-element-a-class">Donner une classe à un élément</h2>
<ol><li>Sélectionnez-le, cliquez sur <strong>Ajouter une classe…</strong> dans <strong>Styles</strong>.</li><li>Choisissez une des <strong>Classes proposées</strong>, ou tapez un nouveau nom et choisissez <strong>Créer « … »</strong>.</li><li>Réglez les styles : chaque élément de cette classe suit. Une deuxième classe forme une combinaison qui ne vaut que pour les éléments qui ont les deux.</li></ol>
<h2 id="manage-classes">Gérer les classes</h2>
<p>Le panneau <strong>Classes</strong> les liste avec leurs utilisations : <strong>Renommer</strong> (partout), <strong>Retirer</strong>, <strong>Aller à l’élément</strong>, <strong>Seulement les classes inutilisées</strong>, et <strong>Regrouper les classes de mêmes valeurs</strong>.</p>
<h2 id="fix-a-value-that-does-not-apply">Corriger une valeur qui ne s'applique pas</h2>
<p>Une alerte orange à côté d'un libellé signifie <strong>Une règle plus forte l’emporte</strong> : elle nomme la règle, puis <strong>Aller à la règle</strong> ou <strong>Y mettre …</strong>.</p>
<h2 id="switch-between-classes-and-per-layer-styles">Passer des classes aux styles par calque</h2>
<p><strong>Paramètres</strong> › <strong>Styles</strong> › <strong>Classes</strong> : <strong>Passer aux styles par calque</strong> donne à chaque calque ses propres réglages (le site publié reste le même, une seule annulation) ; <strong>Regrouper les calques en classes</strong> fait l'inverse.</p>
