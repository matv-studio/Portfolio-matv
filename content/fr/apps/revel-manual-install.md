---
layout: "app--manual-revel"
app: "revel"
title: "Installer et mettre à jour"
slug: "revel-manual-install"
topic: "install"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Prise en main"
chapter_start: false
summary: ""
cover: ""
lead: "Télécharger le bon fichier, ouvrir Revel la première fois, et le garder à jour."
seo:
  title: "Installer et mettre à jour — Manuel de Revel"
  description: "Télécharger le bon fichier, ouvrir Revel la première fois, et le garder à jour."
sections:
  - id: "download-revel"
    title: "Télécharger Revel"
  - id: "install-on-windows"
    title: "Installer sur Windows"
  - id: "install-on-macos"
    title: "Installer sur macOS"
  - id: "install-on-linux"
    title: "Installer sur Linux"
  - id: "update-revel"
    title: "Mettre à jour Revel"
  - id: "change-the-language-or-theme-of-revel"
    title: "Changer la langue ou le thème de Revel"
related:
  - "revel-manual-first-site"
  - "revel-manual-app-settings"
---
<h2 id="download-revel">Télécharger Revel</h2>
<ol><li>Ouvrez la <a href="https://github.com/matv-studio/Revel/releases/latest" target="_blank" rel="noopener">dernière version</a>.</li><li>Sous <strong>Assets</strong>, téléchargez le fichier de votre ordinateur (tableau ci-dessous).</li></ol>
<table><thead><tr><th>Votre ordinateur</th><th>Fichier</th></tr></thead><tbody><tr><td>Windows 10 ou 11</td><td><code>Revel_…_x64-setup.exe</code></td></tr><tr><td>Mac avec puce Apple (M1, M2, M3, M4…)</td><td><code>Revel_…_aarch64.dmg</code></td></tr><tr><td>Mac avec processeur Intel</td><td><code>Revel_…_x64.dmg</code></td></tr><tr><td>Linux</td><td><code>Revel_…_amd64.AppImage</code></td></tr></tbody></table>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Quel Mac avez-vous ? Menu Pomme › <strong>À propos de ce Mac</strong> : « Puce Apple M… » ou « Processeur Intel ».</p></aside>
<h2 id="install-on-windows">Installer sur Windows</h2>
<ol><li>Double-cliquez sur <code>Revel_…_x64-setup.exe</code>.</li><li>Si « Windows a protégé votre ordinateur » s'affiche, cliquez sur <strong>Informations complémentaires</strong>, puis <strong>Exécuter quand même</strong>.</li><li>Suivez l'installation, puis ouvrez Revel depuis le menu Démarrer.</li></ol>
<h2 id="install-on-macos">Installer sur macOS</h2>
<ol><li>Ouvrez le fichier <code>.dmg</code> et glissez <strong>Revel</strong> sur <strong>Applications</strong>.</li><li>Ouvrez Revel depuis Applications.</li><li>Si macOS refuse de l'ouvrir, allez dans Réglages Système › <strong>Confidentialité et sécurité</strong> et cliquez sur <strong>Ouvrir quand même</strong> à côté du message sur Revel (macOS 14 ou plus ancien : clic droit sur Revel › <strong>Ouvrir</strong>).</li></ol>
<h2 id="install-on-linux">Installer sur Linux</h2>
<ol><li>Rendez l'AppImage exécutable : clic droit › Propriétés › <strong>Autoriser l'exécution</strong>, ou <code>chmod +x Revel_*.AppImage</code>.</li><li>Double-cliquez dessus.</li><li>Rien ne se passe sur Ubuntu ? Installez FUSE 2 : <code>sudo apt install libfuse2t64</code> (24.04 et suivantes).</li></ol>
<h2 id="update-revel">Mettre à jour Revel</h2>
<ol><li>Quand une nouvelle version existe, un bouton <strong>Version x.y.z</strong> apparaît en haut à droite. Cliquez dessus.</li><li>Dans <strong>Mises à jour</strong>, cliquez sur <strong>Installer et redémarrer</strong>. Revel vérifie la signature de la mise à jour, l'installe et redémarre avec votre site.</li></ol>
<p>Pour chercher une mise à jour vous-même : Réglages de Revel (l'engrenage en haut à droite) › <strong>Mises à jour</strong> › <strong>Rechercher une mise à jour</strong>. Activez <strong>Recevoir les préversions</strong> pour essayer les versions avant leur sortie.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/app-updates.webp" alt="Mises à jour dans les réglages de Revel" width="1600" height="647" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages de Revel › Mises à jour.</figcaption></figure>
<h2 id="change-the-language-or-theme-of-revel">Changer la langue ou le thème de Revel</h2>
<ol><li>Cliquez sur l'engrenage en haut à droite (<strong>Réglages de Revel</strong>).</li><li>Dans <strong>Général</strong>, choisissez la <strong>Langue</strong> (15 langues) et le <strong>Thème</strong> (Système, Sombre, Clair).</li></ol>
