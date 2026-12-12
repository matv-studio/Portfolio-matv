---
title: "Sécurité"
slug: "security"
chapter: "Sécurité"
chapter_start: true
summary: "Chiffrement, moyens d'ouverture et raccourcis."
cover: "/media/manual/cleis/fr/settings.webp"
lead: "Chiffrement de bout en bout par défaut, cryptographie auditée, et plusieurs façons d'ouvrir Cleis."
seo:
  title: "Sécurité — Manuel de Cleis"
  description: "Chiffrement de bout en bout par défaut, cryptographie auditée, et plusieurs façons d'ouvrir Cleis."
sections: []
related:
  - "first-vault"
  - "shortcuts"
---
<figure class="manual-shot"><img src="/media/manual/cleis/fr/settings.webp" alt="Réglages de Cleis" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Les réglages de Cleis.</figcaption></figure>
<ul><li><strong>Chiffrement de bout en bout par défaut.</strong> Le coffre est scellé par des clés tirées de votre mot de passe maître (Argon2id, AES-256-GCM) ; serveurs et emplacements ne gardent que des données chiffrées.</li><li><strong>Aucune cryptographie maison.</strong> Chaque primitive vient de bibliothèques Rust auditées, par un seul module éprouvé sur des vecteurs officiels.</li><li><strong>Ouvrir Cleis</strong> par le mot de passe maître, un code PIN, Windows Hello ou Touch ID, avec un code d'authentification facultatif, et une clé de récupération hors ligne.</li><li><strong>Certificats épinglés</strong> pour vos propres serveurs et NAS : un certificat changé arrête la synchronisation.</li></ul>
