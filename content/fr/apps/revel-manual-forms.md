---
layout: "app--manual-revel"
app: "revel"
title: "Formulaires"
slug: "revel-manual-forms"
topic: "forms"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Ajouter un formulaire de contact, choisir ses champs et recevoir les messages par e-mail."
seo:
  title: "Formulaires — Manuel de Revel"
  description: "Ajouter un formulaire de contact, choisir ses champs et recevoir les messages par e-mail."
sections:
  - id: "add-a-contact-form"
    title: "Ajouter un formulaire de contact"
  - id: "receive-the-messages"
    title: "Recevoir les messages"
  - id: "send-to-another-address-for-one-form"
    title: "Envoyer un formulaire à une autre adresse"
  - id: "send-to-an-address-depending-on-an-answer"
    title: "Envoyer selon une réponse"
  - id: "set-up-a-field"
    title: "Régler un champ"
related:
  - "revel-manual-shop"
  - "revel-manual-site-settings"
  - "revel-manual-publish"
---
<h2 id="add-a-contact-form">Ajouter un formulaire de contact</h2>
<ol><li><strong>Insérer</strong> › <strong>Formulaires</strong> › <strong>Formulaire</strong> (ou <strong>Sections prêtes</strong> › <strong>Coordonnées</strong> pour une section entière).</li><li>Sélectionnez le formulaire. Dans <strong>Styles</strong>, sous <strong>Champs</strong>, <strong>Ajouter un champ</strong> : Texte, E-mail, Téléphone, Texte long, Liste déroulante, Case à cocher, Boutons radio, Date ou Fichier.</li><li>Glissez les lignes pour réordonner ; cochez <strong>Obligatoire</strong> pour les champs à remplir ; donnez ses <strong>Options</strong> à une liste.</li><li><strong>Après l'envoi</strong> : un <strong>Message</strong> ou <strong>Ouvrir une page</strong> (une page de remerciement).</li></ol>
<h2 id="receive-the-messages">Recevoir les messages</h2>
<ol><li><strong>Paramètres</strong> › <strong>Général</strong> › <strong>Formulaires</strong> : tapez l'<strong>Adresse de réception</strong>, l'<strong>Objet des courriels</strong> et le <strong>Message après l’envoi</strong>.</li><li>Publiez sur un hébergement qui exécute PHP (la plupart des hébergements SFTP). La ligne sous les réglages indique si votre hébergement peut recevoir les formulaires.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>GitHub Pages ne peut pas recevoir de formulaires : il n'exécute pas PHP. Les messages sont envoyés par votre propre hébergement, sans service extérieur, et Revel ajoute une protection contre les robots.</p></aside>
<h2 id="send-to-another-address-for-one-form">Envoyer un formulaire à une autre adresse</h2>
<p>Sélectionnez le formulaire : <strong>Envoyer à</strong> prend une adresse pour ce formulaire seulement (vide : celle du site).</p>
<h2 id="send-to-an-address-depending-on-an-answer">Envoyer selon une réponse</h2>
<p>Dans <strong>Paramètres</strong> › <strong>Formulaires</strong>, <strong>Destinataire selon un champ</strong> : le nom d'un champ (une liste « besoin »), puis <strong>Ajouter une adresse</strong> pour chaque <strong>Valeur choisie</strong>.</p>
<h2 id="set-up-a-field">Régler un champ</h2>
<p>Sélectionnez le champ sur la page : <strong>Type</strong>, <strong>Nom envoyé</strong> (le nom de la réponse dans l'e-mail), <strong>Obligatoire</strong>, <strong>Texte indicatif</strong>, <strong>Lignes visibles</strong> pour un texte long et <strong>Saisie automatique</strong> (ce que le navigateur peut remplir).</p>
