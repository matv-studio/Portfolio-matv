---
title: "Your first vault"
slug: "first-vault"
order: 3
chapter: "Getting started"
chapter_start: false
summary: ""
cover: ""
lead: "A master password, a recovery key kept offline, and a faster way to open Cleis."
seo:
  title: "Your first vault — Cleis manual"
  description: "A master password, a recovery key kept offline, and a faster way to open Cleis."
sections:
  - id: "master-password"
    title: "Master password"
  - id: "recovery-key-and-emergency-kit"
    title: "Recovery key and emergency kit"
  - id: "open-it-faster"
    title: "Open it faster"
  - id: "bring-your-data"
    title: "Bring your data"
related:
  - "security"
  - "vault"
---
<h2 id="master-password">Master password</h2>
<p>On first launch, Cleis creates your vault, sealed with keys derived from your <strong>master password</strong> (Argon2id, AES-256-GCM). Nobody else holds it: choose a long one you can remember.</p>
<h2 id="recovery-key-and-emergency-kit">Recovery key and emergency kit</h2>
<p>Cleis then shows a <strong>recovery key</strong>: it opens the vault if you forget the master password. Save the <strong>Emergency kit</strong> (a PDF) and keep it offline, printed or on a drive in a drawer.</p>
<h2 id="open-it-faster">Open it faster</h2>
<p><strong>Settings › Account</strong> lets Cleis open with a PIN, Windows Hello or Touch ID instead of the master password, with an optional authenticator code. <kbd>Ctrl</kbd>+<kbd>L</kbd> locks Cleis at any time.</p>
<h2 id="bring-your-data">Bring your data</h2>
<p><strong>Settings › Import &amp; export</strong> brings passwords from a CSV file or a Bitwarden export, and pages from a Notion export. Contacts come from Outlook, Google, Thunderbird or LinkedIn; see <a href="/cleis/manual/contacts/">Contacts</a>.</p>
