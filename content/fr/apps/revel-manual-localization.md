---
layout: "app--manual-revel"
app: "revel"
title: "Langues"
slug: "revel-manual-localization"
topic: "localization"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Contenus"
chapter_start: false
summary: ""
cover: ""
lead: "Ajouter une langue, traduire les pages, les menus et le CMS, à la main ou automatiquement."
seo:
  title: "Langues — Manuel de Revel"
  description: "Ajouter une langue, traduire les pages, les menus et le CMS, à la main ou automatiquement."
sections:
  - id: "add-a-language"
    title: "Ajouter une langue"
  - id: "translate-the-texts"
    title: "Traduire les textes"
  - id: "translate-automatically"
    title: "Traduire automatiquement"
  - id: "let-visitors-change-language"
    title: "Laisser les visiteurs changer de langue"
  - id: "rename-or-remove-a-language"
    title: "Renommer ou retirer une langue"
related:
  - "revel-manual-cms"
  - "revel-manual-navigation"
  - "revel-manual-app-settings"
---
<figure class="manual-shot"><img src="/media/manual/revel/fr/view-locales.webp" alt="La vue Localisation" width="1600" height="1670" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Localisation : chaque langue avec sa progression, puis les textes à traduire.</figcaption></figure>
<h2 id="add-a-language">Ajouter une langue</h2>
<ol><li>Cliquez sur <strong>Localisation</strong> en haut, puis <strong>Ajouter une langue</strong>.</li><li>Choisissez-la (ou <strong>Autre langue…</strong> et son code). Ses pages ont leurs propres adresses (<code>/en/…</code>).</li><li>Laissez <strong>Publiée</strong> désactivé pendant la traduction : la langue n'est alors visible que dans Revel.</li></ol>
<h2 id="translate-the-texts">Traduire les textes</h2>
<ol><li>Choisissez la langue, puis l'onglet <strong>Pages</strong> : chaque texte des pages, gabarits et composants.</li><li>Tapez chaque <strong>Traduction</strong> ; <strong>À traduire</strong> ne montre que ce qui reste.</li><li><strong>Données</strong> : les informations du site et les menus. <strong>Contenus</strong> : les contenus du CMS, traduits dans le CMS.</li></ol>
<p>Vous pouvez aussi traduire sur la page : choisissez la <strong>Langue affichée</strong> dans la barre de l'éditeur et modifiez les textes ; le texte d'origine s'affiche en gris.</p>
<h2 id="translate-automatically">Traduire automatiquement</h2>
<ol><li>Une fois : Réglages de Revel › <strong>Traduction automatique</strong> › <strong>Télécharger</strong> la langue (depuis Hugging Face ; la traduction se fait ensuite sur votre ordinateur, vos textes ne sont jamais envoyés).</li><li>Dans <strong>Localisation</strong>, <strong>Traduire automatiquement</strong>, ajoutez les noms de marque aux <strong>Mots à garder tels quels</strong>, puis <strong>Traduire</strong>.</li><li>Les traductions automatiques sont en violet : relisez-les, puis <strong>Marquer comme relu</strong> (ou <strong>Tout marquer comme relu</strong>).</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/app-translate.webp" alt="La traduction automatique dans les réglages de Revel" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages de Revel › Traduction automatique.</figcaption></figure>
<h2 id="let-visitors-change-language">Laisser les visiteurs changer de langue</h2>
<p><strong>Insérer</strong> › <strong>Navigation</strong> › <strong>Sélecteur de langue</strong> (voir <a href="/revel/manual/navigation/">Menus et liens</a>). Indiquez l'adresse publique du site dans <strong>Paramètres</strong> › <strong>Général</strong> pour que les moteurs de recherche relient les langues.</p>
<h2 id="rename-or-remove-a-language">Renommer ou retirer une langue</h2>
<p><strong>Renommer</strong> règle le nom affiché dans le sélecteur ; <strong>Retirer la langue</strong> supprime ses traductions de pages (<kbd>Ctrl</kbd>+<kbd>Z</kbd> l'annule).</p>
