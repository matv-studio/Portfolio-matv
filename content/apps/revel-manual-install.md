---
layout: "app--manual-revel"
app: "revel"
title: "Installing and updating"
slug: "revel-manual-install"
topic: "install"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 2
chapter: "Getting started"
chapter_start: false
summary: ""
cover: ""
lead: "Download the right file, open Revel the first time, and keep it up to date."
seo:
  title: "Installing and updating — Revel manual"
  description: "Download the right file, open Revel the first time, and keep it up to date."
sections:
  - id: "download-revel"
    title: "Download Revel"
  - id: "install-on-windows"
    title: "Install on Windows"
  - id: "install-on-macos"
    title: "Install on macOS"
  - id: "install-on-linux"
    title: "Install on Linux"
  - id: "update-revel"
    title: "Update Revel"
  - id: "change-the-language-or-theme-of-revel"
    title: "Change the language or theme of Revel"
related:
  - "revel-manual-first-site"
  - "revel-manual-app-settings"
---
<h2 id="download-revel">Download Revel</h2>
<ol><li>Open the <a href="https://github.com/matv-studio/Revel/releases/latest" target="_blank" rel="noopener">latest release</a>.</li><li>Under <strong>Assets</strong>, download the file for your computer (table below).</li></ol>
<table><thead><tr><th>Your computer</th><th>File</th></tr></thead><tbody><tr><td>Windows 10 or 11</td><td><code>Revel_…_x64-setup.exe</code></td></tr><tr><td>Mac with Apple silicon (M1, M2, M3, M4…)</td><td><code>Revel_…_aarch64.dmg</code></td></tr><tr><td>Mac with an Intel processor</td><td><code>Revel_…_x64.dmg</code></td></tr><tr><td>Linux</td><td><code>Revel_…_amd64.AppImage</code></td></tr></tbody></table>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>Not sure which Mac you have? Apple menu › <strong>About This Mac</strong>: “Chip Apple M…” or “Processor Intel”.</p></aside>
<h2 id="install-on-windows">Install on Windows</h2>
<ol><li>Double-click <code>Revel_…_x64-setup.exe</code>.</li><li>If “Windows protected your PC” appears, click <strong>More info</strong>, then <strong>Run anyway</strong>.</li><li>Follow the installer, then open Revel from the Start menu.</li></ol>
<h2 id="install-on-macos">Install on macOS</h2>
<ol><li>Open the <code>.dmg</code> file and drag <strong>Revel</strong> onto <strong>Applications</strong>.</li><li>Open Revel from Applications.</li><li>If macOS refuses to open it, go to System Settings › <strong>Privacy &amp; Security</strong> and click <strong>Open Anyway</strong> next to the message about Revel (macOS 14 or older: right-click Revel › <strong>Open</strong>).</li></ol>
<h2 id="install-on-linux">Install on Linux</h2>
<ol><li>Make the AppImage executable: right-click › Properties › <strong>Allow executing</strong>, or run <code>chmod +x Revel_*.AppImage</code>.</li><li>Double-click it.</li><li>Nothing happens on Ubuntu? Install FUSE 2: <code>sudo apt install libfuse2t64</code> (24.04 and later).</li></ol>
<h2 id="update-revel">Update Revel</h2>
<ol><li>When a new version exists, a <strong>Version x.y.z</strong> button appears at the top right. Click it.</li><li>In <strong>Updates</strong>, click <strong>Install and restart</strong>. Revel checks the update's signature, installs it and starts again with your site.</li></ol>
<p>To look for an update yourself: Revel settings (the gear at the top right) › <strong>Updates</strong> › <strong>Check for updates</strong>. Turn on <strong>Receive pre-releases</strong> to try versions before their release.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/app-updates.webp" alt="Updates in Revel settings" width="1600" height="647" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Revel settings › Updates.</figcaption></figure>
<h2 id="change-the-language-or-theme-of-revel">Change the language or theme of Revel</h2>
<ol><li>Click the gear at the top right (<strong>Revel settings</strong>).</li><li>In <strong>General</strong>, choose the <strong>Language</strong> (15 languages) and the <strong>Theme</strong> (System, Dark, Light).</li></ol>
