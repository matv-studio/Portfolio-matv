---
layout: "app--manual-revel"
app: "revel"
title: "Texte"
slug: "revel-manual-text"
topic: "text"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Écrire sur la page, mettre en forme des mots ou des lettres, et ajouter des liens dans une phrase."
seo:
  title: "Texte — Manuel de Revel"
  description: "Écrire sur la page, mettre en forme des mots ou des lettres, et ajouter des liens dans une phrase."
sections:
  - id: "write-or-change-a-text"
    title: "Écrire ou changer un texte"
  - id: "format-words-or-letters"
    title: "Mettre en forme des mots ou des lettres"
  - id: "remove-formatting"
    title: "Retirer une mise en forme"
  - id: "reuse-a-formatting"
    title: "Réutiliser une mise en forme"
  - id: "add-a-link-inside-a-sentence"
    title: "Ajouter un lien dans une phrase"
  - id: "reuse-a-text-everywhere"
    title: "Réutiliser un texte partout"
  - id: "limit-a-text-to-a-few-lines"
    title: "Limiter un texte à quelques lignes"
related:
  - "revel-manual-text-styles"
  - "revel-manual-styles-panel"
  - "revel-manual-localization"
---
<h2 id="write-or-change-a-text">Écrire ou changer un texte</h2>
<ol><li>Double-cliquez sur le texte dans la page.</li><li>Tapez. <kbd>Entrée</kbd> valide, <kbd>Maj</kbd>+<kbd>Entrée</kbd> commence une nouvelle ligne, <kbd>Échap</kbd> annule.</li></ol>
<p>Le champ <strong>Texte</strong> en haut de <strong>Styles</strong> modifie aussi le texte de l'élément sélectionné.</p>
<h2 id="format-words-or-letters">Mettre en forme des mots ou des lettres</h2>
<ol><li>Double-cliquez sur le texte, puis sélectionnez les lettres à la souris (un double-clic sélectionne un mot).</li><li>La barre <strong>Mise en forme du texte</strong> apparaît au-dessus : style de texte, police, graisse, taille et couleur, puis gras, italique, souligné et lien.</li><li><strong>Plus</strong> ajoute l'interlettrage, la casse, <strong>Exposant</strong>, <strong>Indice</strong>, <strong>Barré</strong> et <strong>Surlignage</strong>.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/fr/text-edit.webp" alt="Des lettres choisies dans un titre, avec la barre de texte au-dessus" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Lettres choisies : la barre de texte et le panneau Styles n'agissent que sur elles.</figcaption></figure>
<p>Pendant que des lettres sont choisies, <strong>Styles</strong> affiche <strong>Sélection</strong> avec leur nombre : chaque réglage du panneau (ombre, fond, espacement…) ne vaut alors que pour ces lettres. <kbd>Échap</kbd> ou <strong>Revenir au calque entier</strong> revient au texte entier.</p>
<h2 id="remove-formatting">Retirer une mise en forme</h2>
<p>Sélectionnez les lettres, puis <strong>Plus</strong> › <strong>Effacer la mise en forme</strong> (les liens restent). <kbd>Ctrl</kbd>+<kbd>B</kbd> et <kbd>Ctrl</kbd>+<kbd>I</kbd> activent et retirent gras et italique.</p>
<h2 id="reuse-a-formatting">Réutiliser une mise en forme</h2>
<p>Après avoir mis des lettres en forme, <strong>Plus</strong> › <strong>Créer un style de texte…</strong> l'enregistre comme style de texte ; choisissez-le ensuite depuis le premier bouton de la barre. Voir <a href="/revel/manual/text-styles/">Styles de texte</a>.</p>
<h2 id="add-a-link-inside-a-sentence">Ajouter un lien dans une phrase</h2>
<ol><li>Sélectionnez les mots, puis cliquez sur le bouton de lien de la barre.</li><li>Tapez l'adresse et appuyez sur <kbd>Entrée</kbd>. Pour le retirer : <strong>Retirer le lien</strong>.</li></ol>
<h2 id="reuse-a-text-everywhere">Réutiliser un texte partout</h2>
<p>Numéro de téléphone, adresse, horaires : écrivez-les une fois dans <strong>Paramètres</strong> › <strong>Général</strong> › <strong>Informations du site</strong>, puis reliez un texte à eux avec le bouton de lien à côté de son champ <strong>Texte</strong>. Changés là, ils changent sur chaque page.</p>
<h2 id="limit-a-text-to-a-few-lines">Limiter un texte à quelques lignes</h2>
<p>Dans <strong>Styles</strong> › <strong>Texte</strong> : <strong>Tronquer</strong> garde une ligne terminée par « … », <strong>Lignes max</strong> garde un nombre de lignes. <strong>Coupure</strong> › <strong>Lignes équilibrées</strong> égalise les lignes d'un titre.</p>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Sur un site en français, Revel applique la typographie française à la publication : apostrophes typographiques et espaces insécables avant « ? ! ; : % » et dans les guillemets (<strong>Paramètres</strong> › <strong>Général</strong> › <strong>Typographie française</strong>).</p></aside>
