---
layout: "app--manual-cleis"
app: "cleis"
title: "Security"
slug: "cleis-manual-security"
topic: "security"
app_name: "Cleis"
app_link: "/cleis/"
home: "/cleis/manual/"
order: 13
chapter: "Sync and teams"
chapter_start: false
summary: ""
cover: ""
lead: "How Cleis protects your data, and the settings that keep it safe."
seo:
  title: "Security — Cleis manual"
  description: "How Cleis protects your data, and the settings that keep it safe."
sections:
  - id: "what-protects-your-data"
    title: "What protects your data"
  - id: "change-the-master-password"
    title: "Change the master password"
  - id: "make-a-new-recovery-key"
    title: "Make a new recovery key"
  - id: "ask-for-a-code-when-cleis-opens"
    title: "Ask for a code when Cleis opens"
  - id: "lock-cleis"
    title: "Lock Cleis"
related:
  - "cleis-manual-first-vault"
  - "cleis-manual-organizations"
---
<figure class="manual-shot"><img src="/media/manual/cleis/en/settings.webp" alt="Cleis settings" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Settings: My account, then each organization.</figcaption></figure>
<h2 id="what-protects-your-data">What protects your data</h2>
<ul><li>End-to-end encryption by default: the vault is sealed with keys derived from your master password (Argon2id, AES-256-GCM).</li><li>No home-made cryptography: audited Rust crates, tested against official vectors.</li><li>Pinned certificates for your servers and NAS: a changed certificate stops the sync.</li></ul>
<h2 id="change-the-master-password">Change the master password</h2>
<p><strong>Settings</strong> › <strong>Security</strong> › <strong>Change the password</strong>.</p>
<h2 id="make-a-new-recovery-key">Make a new recovery key</h2>
<p><strong>Settings</strong> › <strong>Security</strong> › <strong>Recovery key</strong> › <strong>New key</strong> (the previous one stops working), then save the <strong>Emergency kit</strong> again.</p>
<h2 id="ask-for-a-code-when-cleis-opens">Ask for a code when Cleis opens</h2>
<p><strong>Settings</strong> › <strong>Security</strong> › <strong>Two-factor authentication</strong> (<strong>2FA when Cleis opens</strong>): scan with an authenticator app, then type its code.</p>
<h2 id="lock-cleis">Lock Cleis</h2>
<p><kbd>Ctrl</kbd>+<kbd>L</kbd> or the lock at the top left. <strong>After inactivity</strong> and <strong>What locks</strong> (all of Cleis or some tabs) are in <strong>Settings</strong> › <strong>Security</strong>.</p>
