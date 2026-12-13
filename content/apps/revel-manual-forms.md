---
layout: "app--manual-revel"
app: "revel"
title: "Forms"
slug: "revel-manual-forms"
topic: "forms"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 14
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Add a contact form, choose its fields and receive the messages by email."
seo:
  title: "Forms — Revel manual"
  description: "Add a contact form, choose its fields and receive the messages by email."
sections:
  - id: "add-a-contact-form"
    title: "Add a contact form"
  - id: "receive-the-messages"
    title: "Receive the messages"
  - id: "send-to-another-address-for-one-form"
    title: "Send to another address for one form"
  - id: "send-to-an-address-depending-on-an-answer"
    title: "Send to an address depending on an answer"
  - id: "set-up-a-field"
    title: "Set up a field"
related:
  - "revel-manual-shop"
  - "revel-manual-site-settings"
  - "revel-manual-publish"
---
<h2 id="add-a-contact-form">Add a contact form</h2>
<ol><li><strong>Insert</strong> › <strong>Forms</strong> › <strong>Form</strong> (or <strong>Sections</strong> › <strong>Contact</strong> for a whole section).</li><li>Select the form. In <strong>Styles</strong>, under <strong>Fields</strong>, <strong>Add a field</strong>: Text, Email, Phone, Long text, Dropdown, Checkbox, Radio buttons, Date or File.</li><li>Drag the rows to reorder; tick <strong>Required</strong> for the fields that must be filled; give a list its <strong>Options</strong>.</li><li><strong>After sending</strong>: a <strong>Message</strong> or <strong>Open a page</strong> (a thank-you page).</li></ol>
<h2 id="receive-the-messages">Receive the messages</h2>
<ol><li><strong>Settings</strong> › <strong>General</strong> › <strong>Forms</strong>: type the <strong>Receiving address</strong>, the <strong>Email subject</strong> and the <strong>Message after sending</strong>.</li><li>Publish on a hosting that runs PHP (most SFTP hosts). The line under the settings says whether your hosting can receive forms.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>GitHub Pages cannot receive forms: it runs no PHP. Messages are sent by your own hosting, with no outside service, and Revel adds protection against robots.</p></aside>
<h2 id="send-to-another-address-for-one-form">Send to another address for one form</h2>
<p>Select the form: <strong>Send to</strong> takes an address for this form only (empty: the site's address).</p>
<h2 id="send-to-an-address-depending-on-an-answer">Send to an address depending on an answer</h2>
<p>In <strong>Settings</strong> › <strong>Forms</strong>, <strong>Recipient by field</strong>: the name of a field (a “need” list), then <strong>Add an address</strong> for each <strong>Chosen value</strong>.</p>
<h2 id="set-up-a-field">Set up a field</h2>
<p>Select the field on the page: <strong>Type</strong>, <strong>Sent name</strong> (the name of the answer in the email), <strong>Required</strong>, <strong>Placeholder text</strong>, <strong>Visible lines</strong> for a long text and <strong>Autofill</strong> (what the browser may fill in).</p>
