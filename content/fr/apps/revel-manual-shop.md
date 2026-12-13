---
layout: "app--manual-revel"
app: "revel"
title: "Panier et commandes"
slug: "revel-manual-shop"
topic: "shop"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Vendre quelques produits : boutons « Ajouter au panier », un panier et une commande envoyée par e-mail."
seo:
  title: "Panier et commandes — Manuel de Revel"
  description: "Vendre quelques produits : boutons « Ajouter au panier », un panier et une commande envoyée par e-mail."
sections:
  - id: "add-an-add-to-cart-button"
    title: "Ajouter un bouton « Ajouter au panier »"
  - id: "add-the-cart"
    title: "Ajouter le panier"
  - id: "show-the-number-of-items"
    title: "Afficher le nombre d'articles"
related:
  - "revel-manual-forms"
  - "revel-manual-lists"
---
<p>Le panier de Revel prend des commandes sans paiement en ligne : le visiteur remplit le panier, puis envoie la commande par un formulaire, reçue par e-mail comme les <a href="/revel/manual/forms/">formulaires</a>.</p>
<h2 id="add-an-add-to-cart-button">Ajouter un bouton « Ajouter au panier »</h2>
<ol><li><strong>Insérer</strong> › <strong>Boutique</strong> › <strong>Ajouter au panier</strong>, à côté d'un produit.</li><li>Dans <strong>Styles</strong>, tapez le <strong>Produit</strong> et son <strong>Prix</strong> (nombre sans devise), ou reliez-les aux champs d'un contenu du CMS dans une liste de produits.</li></ol>
<h2 id="add-the-cart">Ajouter le panier</h2>
<ol><li>Créez une page « Panier » (<a href="/revel/manual/pages/">Pages</a>), puis <strong>Insérer</strong> › <strong>Boutique</strong> › <strong>Panier</strong>.</li><li>Choisissez la <strong>Monnaie</strong> (code de trois lettres : EUR, USD…).</li><li>Stylez la ligne d'article, le total et le message « Panier vide » ; les champs du formulaire de commande sont envoyés avec la commande.</li></ol>
<h2 id="show-the-number-of-items">Afficher le nombre d'articles</h2>
<p><strong>Insérer</strong> › <strong>Boutique</strong> › <strong>Pastille de panier</strong> dans la barre de navigation : une icône de panier avec le nombre d'articles, reliée à la page du panier.</p>
