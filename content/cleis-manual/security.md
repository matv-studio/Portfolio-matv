---
title: "Security"
slug: "security"
order: 13
chapter: "Security"
chapter_start: true
summary: "Encryption, opening methods and shortcuts."
cover: "/media/manual/cleis/en/settings.webp"
lead: "End-to-end encryption by default, audited cryptography, and several ways to open Cleis."
seo:
  title: "Security — Cleis manual"
  description: "End-to-end encryption by default, audited cryptography, and several ways to open Cleis."
sections: []
related:
  - "first-vault"
  - "shortcuts"
---
<figure class="manual-shot"><img src="/media/manual/cleis/en/settings.webp" alt="Cleis settings" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Cleis's settings.</figcaption></figure>
<ul><li><strong>End-to-end encryption by default.</strong> The vault is sealed with keys derived from your master password (Argon2id, AES-256-GCM); servers and sync places hold only encrypted data.</li><li><strong>No home-made cryptography.</strong> Every primitive comes from audited Rust crates, through one crate tested against official vectors.</li><li><strong>Opening Cleis</strong> with the master password, a PIN, Windows Hello or Touch ID, with an optional authenticator code, and an offline recovery key.</li><li><strong>Certificates pinned</strong> for your own servers and NAS: a changed certificate stops the sync.</li></ul>
