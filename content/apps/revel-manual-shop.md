---
layout: "app--manual-revel"
app: "revel"
title: "Cart and orders"
slug: "revel-manual-shop"
topic: "shop"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 15
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Sell a few products: “Add to cart” buttons, a cart and an order sent by email."
seo:
  title: "Cart and orders — Revel manual"
  description: "Sell a few products: “Add to cart” buttons, a cart and an order sent by email."
sections:
  - id: "add-an-add-to-cart-button"
    title: "Add an “Add to cart” button"
  - id: "add-the-cart"
    title: "Add the cart"
  - id: "show-the-number-of-items"
    title: "Show the number of items"
related:
  - "revel-manual-forms"
  - "revel-manual-lists"
---
<p>Revel's cart takes orders without online payment: the visitor fills the cart, then sends the order through a form, received by email like the <a href="/revel/manual/forms/">forms</a>.</p>
<h2 id="add-an-add-to-cart-button">Add an “Add to cart” button</h2>
<ol><li><strong>Insert</strong> › <strong>Shop</strong> › <strong>Add to cart</strong>, next to a product.</li><li>In <strong>Styles</strong>, type the <strong>Product</strong> and its <strong>Price</strong> (number without currency), or link them to the fields of a CMS item in a product list.</li></ol>
<h2 id="add-the-cart">Add the cart</h2>
<ol><li>Create a “Cart” page (<a href="/revel/manual/pages/">Pages</a>), then <strong>Insert</strong> › <strong>Shop</strong> › <strong>Cart</strong>.</li><li>Choose the <strong>Currency</strong> (three-letter code: EUR, USD…).</li><li>Style the item row, the total and the “Empty cart” message; the order form's fields are sent with the order.</li></ol>
<h2 id="show-the-number-of-items">Show the number of items</h2>
<p><strong>Insert</strong> › <strong>Shop</strong> › <strong>Cart badge</strong> in the navigation bar: a cart icon with the number of items, linked to the cart page.</p>
