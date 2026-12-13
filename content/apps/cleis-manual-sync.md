---
layout: "app--manual-cleis"
app: "cleis"
title: "Sync and backups"
slug: "cleis-manual-sync"
topic: "sync"
app_name: "Cleis"
app_link: "/cleis/"
home: "/cleis/manual/"
order: 11
chapter: "Sync and teams"
chapter_start: true
summary: "Sync, organizations, security and shortcuts."
cover: "/media/manual/cleis/en/sync.webp"
lead: "Keep your vault in step on all your computers and back it up."
seo:
  title: "Sync and backups — Cleis manual"
  description: "Keep your vault in step on all your computers and back it up."
sections:
  - id: "sync-your-vault"
    title: "Sync your vault"
  - id: "back-up-and-restore"
    title: "Back up and restore"
  - id: "open-the-vault-on-a-new-computer"
    title: "Open the vault on a new computer"
  - id: "move-the-vault-to-another-folder"
    title: "Move the vault to another folder"
related:
  - "cleis-manual-first-vault"
  - "cleis-manual-organizations"
---
<figure class="manual-shot"><img src="/media/manual/cleis/en/sync.webp" alt="Settings › Sync &amp; backups" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Sync &amp; backups: the places, backups and new computers.</figcaption></figure>
<h2 id="sync-your-vault">Sync your vault</h2>
<ol><li><strong>Settings</strong> › <strong>Sync &amp; backups</strong> › <strong>Add a place</strong>.</li><li>Choose OneDrive, Google Drive, a NAS (Synology, QNAP, Nextcloud over WebDAV), an SFTP server, a GitHub private repository, or any folder, and sign in.</li><li>Cleis sends only what changed. <strong>Sync now</strong> forces it.</li></ol>
<p>The first place is the <strong>Main</strong> one; others hold a copy. <strong>Make main</strong> changes it.</p>
<h2 id="back-up-and-restore">Back up and restore</h2>
<p>Cleis keeps dated <strong>Backups</strong> on each computer. <strong>Back up now</strong> makes one; select a backup and <strong>Restore</strong> to go back (nothing newer is lost).</p>
<h2 id="open-the-vault-on-a-new-computer">Open the vault on a new computer</h2>
<p>Install Cleis, <strong>Restore my vault</strong>, choose the place, type the master password. <strong>New device</strong> says what a new computer needs.</p>
<h2 id="move-the-vault-to-another-folder">Move the vault to another folder</h2>
<p><strong>Move the vault</strong>, choose the folder: Cleis moves the vault, its files and backups, then restarts.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>A sync place only ever holds the encrypted vault.</p></aside>
