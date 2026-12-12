---
title: "Installer et mettre à jour"
slug: "install"
chapter: "Prise en main"
chapter_start: false
summary: ""
cover: ""
lead: "Quel fichier télécharger, l'avertissement du premier lancement, et l'arrivée des mises à jour."
seo:
  title: "Installer et mettre à jour — Manuel de Revel"
  description: "Quel fichier télécharger, l'avertissement du premier lancement, et l'arrivée des mises à jour."
sections:
  - id: "download"
    title: "Télécharger"
  - id: "first-launch"
    title: "Premier lancement"
  - id: "updates"
    title: "Mises à jour"
related:
  - "first-site"
  - "faq"
---
<h2 id="download">Télécharger</h2>
<p>Ouvrez la <a href="https://github.com/matv-studio/Revel/releases/latest" target="_blank" rel="noopener">dernière version</a> et, sous « Assets », téléchargez le seul fichier de votre ordinateur.</p>
<table><thead><tr><th>Votre ordinateur</th><th>Fichier</th></tr></thead><tbody><tr><td>Windows 10 ou 11</td><td><code>Revel_…_x64-setup.exe</code></td></tr><tr><td>Mac avec puce Apple (M1, M2, M3, M4…)</td><td><code>Revel_…_aarch64.dmg</code></td></tr><tr><td>Mac avec processeur Intel</td><td><code>Revel_…_x64.dmg</code></td></tr><tr><td>Linux (toute distribution récente)</td><td><code>Revel_…_amd64.AppImage</code></td></tr></tbody></table>
<p>Menu Pomme › « À propos de ce Mac » indique « Puce Apple M… » ou « Processeur Intel ». <code>SHA256SUMS.txt</code> donne l'empreinte de chaque fichier, pour vérifier un téléchargement ; les fichiers <code>.app.tar.gz</code> et <code>latest.json</code> servent aux mises à jour automatiques.</p>
<h2 id="first-launch">Premier lancement</h2>
<p>Revel n'est pas encore signé par un certificat d'éditeur : votre système vous avertit la première fois.</p>
<ul><li><strong>Windows</strong> : sur « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis « Exécuter quand même ».</li><li><strong>macOS</strong> : ouvrez le <code>.dmg</code> et glissez Revel dans Applications. Si macOS refuse de l'ouvrir, allez dans Réglages Système › Confidentialité et sécurité et cliquez sur « Ouvrir quand même » à côté du message sur Revel (macOS 14 ou plus ancien : clic droit sur Revel › « Ouvrir »).</li><li><strong>Linux</strong> : rendez l'AppImage exécutable (clic droit › Propriétés › « Autoriser l'exécution », ou <code>chmod +x Revel_*.AppImage</code>), puis double-cliquez dessus. Sous Ubuntu, si rien ne se passe, installez FUSE 2 (<code>sudo apt install libfuse2t64</code> à partir de la 24.04).</li></ul>
<h2 id="updates">Mises à jour</h2>
<p>À chaque lancement, Revel cherche une version plus récente. S'il en existe une, un bouton <strong>Version x.y.z</strong> apparaît en haut à droite ; <strong>Réglages › Mises à jour</strong> l'installe et relance Revel. Chaque mise à jour est vérifiée par sa signature avant d'être installée.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/app-updates.webp" alt="Réglages de Revel, Mises à jour : version installée, Recevoir les préversions, Rechercher une mise à jour" width="1600" height="647" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages › Mises à jour. <strong>Recevoir les préversions</strong> propose aussi les versions d'essai.</figcaption></figure>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>L'interface parle 15 langues : Réglages › Général › Langue.</p></aside>
