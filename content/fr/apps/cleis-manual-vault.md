---
layout: "app--manual-cleis"
app: "cleis"
title: "Mots de passe et éléments"
slug: "cleis-manual-vault"
topic: "vault"
app_name: "Cleis"
app_link: "/cleis/"
home: "/cleis/manual/"
chapter: "Coffre"
chapter_start: true
summary: "Mots de passe, remplissage et rapport de santé."
cover: "/media/manual/cleis/fr/vault.webp"
lead: "Ajouter mots de passe, codes 2FA et abonnements, les ranger en dossiers et les copier."
seo:
  title: "Mots de passe et éléments — Manuel de Cleis"
  description: "Ajouter mots de passe, codes 2FA et abonnements, les ranger en dossiers et les copier."
sections:
  - id: "add-a-password"
    title: "Ajouter un mot de passe"
  - id: "add-a-two-factor-code"
    title: "Ajouter un code à deux facteurs"
  - id: "follow-a-subscription"
    title: "Suivre un abonnement"
  - id: "copy-a-password-or-a-code"
    title: "Copier un mot de passe ou un code"
  - id: "organize-items-in-folders"
    title: "Ranger les éléments en dossiers"
  - id: "add-your-own-columns-and-formulas"
    title: "Ajouter vos colonnes et formules"
  - id: "find-an-item"
    title: "Retrouver un élément"
  - id: "delete-and-restore"
    title: "Supprimer et restaurer"
related:
  - "cleis-manual-autofill"
  - "cleis-manual-health"
  - "cleis-manual-shortcuts"
---
<figure class="manual-shot"><img src="/media/manual/cleis/fr/vault.webp" alt="Le Coffre : dossiers à gauche, éléments en tableau, détails d&#x27;un élément à droite" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Le Coffre avec des données fictives.</figcaption></figure>
<h2 id="add-a-password">Ajouter un mot de passe</h2>
<ol><li>Cliquez sur <strong>+</strong> en haut à droite de la fenêtre (ou <kbd>Ctrl</kbd>+<kbd>N</kbd>).</li><li>Tapez le nom, puis dans le panneau de droite le <strong>Site web</strong>, l'<strong>Identifiant</strong> et le <strong>Mot de passe</strong> ; <strong>Générer un mot de passe</strong> en fait un solide.</li><li><strong>Ajouter un champ</strong> pour le reste (un code, un numéro client).</li></ol>
<p>Cleis enregistre pendant la saisie. <strong>Historique</strong> montre chaque changement, et <strong>Anciens mots de passe</strong> les précédents.</p>
<h2 id="add-a-two-factor-code">Ajouter un code à deux facteurs</h2>
<ol><li>Sur le site, activez la double authentification et demandez la clé de configuration (ou le lien du QR code).</li><li>Dans l'élément, <strong>Ajouter la 2FA</strong>, collez la <strong>Clé ou lien otpauth://</strong>.</li><li>Le code à six chiffres s'affiche dans la liste et se renouvelle tout seul.</li></ol>
<h2 id="follow-a-subscription">Suivre un abonnement</h2>
<p>Remplissez le <strong>Prix</strong> de l'élément (par exemple « 15 € / mois ») et la date de <strong>Renouvellement</strong>. <strong>À renouveler</strong> dans la barre latérale liste ceux qui se renouvellent dans les 30 jours ; le total en bas de la liste montre ce que vous payez par mois ou par an (cliquez pour changer).</p>
<h2 id="copy-a-password-or-a-code">Copier un mot de passe ou un code</h2>
<table><thead><tr><th>Copier</th><th>Touches</th></tr></thead><tbody><tr><td>Identifiant</td><td><kbd>Ctrl</kbd>+<kbd>C</kbd></td></tr><tr><td>Mot de passe</td><td><kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>C</kbd></td></tr><tr><td>Code 2FA</td><td><kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>C</kbd></td></tr></tbody></table>
<p>Un secret copié est effacé après son premier collage (<strong>Vider le presse-papiers après un collage</strong>, dans <strong>Réglages</strong> › <strong>Sécurité</strong>). Pour le taper directement dans une appli, utilisez le <a href="/cleis/manual/autofill/">remplissage</a>.</p>
<h2 id="organize-items-in-folders">Ranger les éléments en dossiers</h2>
<ul><li>Le <strong>+</strong> à côté d'un coffre dans la barre latérale ajoute un dossier (<strong>Nouveau dossier</strong>) ; glissez les éléments dessus.</li><li>L'étoile d'un élément l'ajoute aux <strong>Favoris</strong>.</li><li><strong>Personnaliser</strong> (à côté de la Corbeille) réordonne et supprime les lignes de la barre latérale.</li></ul>
<h2 id="add-your-own-columns-and-formulas">Ajouter vos colonnes et formules</h2>
<ol><li><strong>Colonnes</strong> au-dessus de la liste : montrez, cachez et réordonnez les colonnes.</li><li><strong>Nouvelle colonne…</strong> : texte, nombre, date, liste de choix, case à cocher, fichier, ou une <strong>Formule</strong> comme <code>[Price] * 12</code>.</li></ol>
<h2 id="find-an-item">Retrouver un élément</h2>
<p><kbd>Ctrl</kbd>+<kbd>F</kbd> cherche dans la liste ; <strong>Filtre</strong> la restreint. <strong>Rechercher partout</strong> parcourt éléments, pages, contacts, événements et réglages d'un coup.</p>
<h2 id="delete-and-restore">Supprimer et restaurer</h2>
<p><kbd>Suppr</kbd> met un élément à la <strong>Corbeille</strong> ; <kbd>Ctrl</kbd>+<kbd>Z</kbd> le rétablit. Dans <strong>Corbeille</strong>, restaurez un élément, ou <strong>Vider la corbeille…</strong> pour effacer pour de bon.</p>
