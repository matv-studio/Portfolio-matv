---
layout: "app--manual-revel"
app: "revel"
title: "Publier le site"
slug: "revel-manual-publish"
topic: "publish"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Publication"
chapter_start: false
summary: ""
cover: ""
lead: "Mettre le site en ligne gratuitement ou chez votre hébergeur, puis publier les changements en un clic."
seo:
  title: "Publier le site — Manuel de Revel"
  description: "Mettre le site en ligne gratuitement ou chez votre hébergeur, puis publier les changements en un clic."
sections:
  - id: "preview-the-site"
    title: "Prévisualiser le site"
  - id: "put-the-site-online-for-free-github-pages"
    title: "Mettre le site en ligne gratuitement (GitHub Pages)"
  - id: "publish-on-your-hosting-sftp"
    title: "Publier chez votre hébergeur (SFTP)"
  - id: "publish-changes"
    title: "Publier les changements"
  - id: "check-changes-before-the-public-site"
    title: "Vérifier avant le site public"
  - id: "go-back-to-the-previous-publication"
    title: "Revenir à la publication précédente"
  - id: "use-your-domain-name"
    title: "Utiliser votre nom de domaine"
  - id: "export-the-sites-files"
    title: "Exporter les fichiers du site"
  - id: "share-the-site-as-a-template"
    title: "Partager le site comme modèle"
related:
  - "revel-manual-site-settings"
  - "revel-manual-versions"
  - "revel-manual-forms"
---
<h2 id="preview-the-site">Prévisualiser le site</h2>
<p><strong>Aperçu</strong> (en haut à droite) ouvre le site tel qu'il sera publié, à la page en cours ; <kbd>Maj</kbd>+clic l'ouvre dans une nouvelle fenêtre. <strong>Tablette</strong>, <strong>Mobile</strong>, <strong>Recharger</strong>, et <strong>Fermer</strong> (<kbd>Échap</kbd>).</p>
<h2 id="put-the-site-online-for-free-github-pages">Mettre le site en ligne gratuitement (GitHub Pages)</h2>
<ol><li>Cliquez sur <strong>Publier</strong> en haut à droite.</li><li><strong>Se connecter à GitHub</strong> : Revel affiche un code ; <strong>Copier le code et ouvrir github.com</strong>, collez-le et autorisez Revel. Créer un compte GitHub est gratuit.</li><li><strong>Nommer le site</strong>, puis <strong>Mettre en ligne</strong> : Revel crée le dépôt, envoie le site et active GitHub Pages. Le site est en ligne en quelques minutes.</li></ol>
<h2 id="publish-on-your-hosting-sftp">Publier chez votre hébergeur (SFTP)</h2>
<ol><li><strong>Paramètres</strong> › <strong>Publication</strong> › <strong>Ajouter un hébergement</strong>.</li><li>Choisissez votre <strong>Hébergeur</strong> (OVHcloud, o2switch, Infomaniak, Hostinger, IONOS) ou <strong>Autre</strong> : les lignes dessous disent où trouver les accès dans votre <strong>Espace client</strong>.</li><li>Tapez le serveur, l'identifiant et le mot de passe (gardés dans le trousseau du système), puis <strong>Se connecter</strong>.</li><li>Choisissez le <strong>Dossier du site</strong> sur le serveur (Revel propose l'habituel), puis enregistrez.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/fr/set-publish.webp" alt="Paramètres › Publication" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Publication : les hébergements du site.</figcaption></figure>
<h2 id="publish-changes">Publier les changements</h2>
<ol><li>Cliquez sur <strong>Publier</strong> : chaque hébergement montre sa dernière publication et les pages modifiées.</li><li>Décochez une page pour la laisser de côté cette fois (<strong>Inclure dans la publication</strong>).</li><li><strong>Publier</strong>. Revel vérifie d'abord liens cassés, images lourdes, textes alternatifs et titres manquants (<strong>Avant de publier</strong>) : corrigez-les, ou <strong>Publier quand même</strong>.</li><li><strong>Voir le site</strong> l'ouvre.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/fr/publish.webp" alt="Le panneau Publier" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Publier : les hébergements et ce qui a changé depuis la dernière publication.</figcaption></figure>
<h2 id="check-changes-before-the-public-site">Vérifier avant le site public</h2>
<p>Ajoutez un second hébergement réglé sur <strong>Version de test</strong> (une autre adresse) : publiez-y d'abord, puis sur le <strong>Site public</strong>.</p>
<h2 id="go-back-to-the-previous-publication">Revenir à la publication précédente</h2>
<p>Dans <strong>Publier</strong>, le bouton de retour de l'hébergement (<strong>Revenir à la publication du …</strong>) remet en ligne la version précédente.</p>
<h2 id="use-your-domain-name">Utiliser votre nom de domaine</h2>
<ol><li>Dans les réglages de l'hébergement, <strong>Nom de domaine</strong> : tapez votre domaine.</li><li>Créez les <strong>Enregistrements à créer</strong> indiqués chez votre registraire de domaine.</li><li><strong>Vérifier</strong> : Revel dit si le domaine pointe vers l'hébergement, montre votre site et a le HTTPS. Un changement peut prendre jusqu'à 48 heures.</li></ol>
<h2 id="export-the-sites-files">Exporter les fichiers du site</h2>
<p><strong>Paramètres</strong> › <strong>Publication</strong> › <strong>Exporter le site</strong> : les fichiers terminés dans un dossier, pour héberger le site ailleurs ou l'archiver.</p>
<h2 id="share-the-site-as-a-template">Partager le site comme modèle</h2>
<p><strong>Paramètres</strong> › <strong>Publication</strong> › <strong>Modèle</strong> : nom, catégorie et vignette, puis <strong>Enregistrer…</strong> (un fichier <code>.revel-template</code> léger) ou <strong>Envoyer</strong> au catalogue GitHub de votre équipe.</p>
