---
title: "Installing and updating"
slug: "install"
order: 2
chapter: "Getting started"
chapter_start: false
summary: ""
cover: ""
lead: "Which file to download, the first-launch warning, and how updates arrive."
seo:
  title: "Installing and updating — Revel manual"
  description: "Which file to download, the first-launch warning, and how updates arrive."
sections:
  - id: "download"
    title: "Download"
  - id: "first-launch"
    title: "First launch"
  - id: "updates"
    title: "Updates"
related:
  - "first-site"
  - "faq"
---
<h2 id="download">Download</h2>
<p>Open the <a href="https://github.com/matv-studio/Revel/releases/latest" target="_blank" rel="noopener">latest release</a> and, under “Assets”, download the one file for your computer.</p>
<table><thead><tr><th>Your computer</th><th>File</th></tr></thead><tbody><tr><td>Windows 10 or 11</td><td><code>Revel_…_x64-setup.exe</code></td></tr><tr><td>Mac with Apple silicon (M1, M2, M3, M4…)</td><td><code>Revel_…_aarch64.dmg</code></td></tr><tr><td>Mac with an Intel processor</td><td><code>Revel_…_x64.dmg</code></td></tr><tr><td>Linux (any recent distribution)</td><td><code>Revel_…_amd64.AppImage</code></td></tr></tbody></table>
<p>Apple menu › “About This Mac” shows “Chip Apple M…” or “Processor Intel”. <code>SHA256SUMS.txt</code> lists the checksum of every file, to check a download; the <code>.app.tar.gz</code> and <code>latest.json</code> files are used by automatic updates.</p>
<h2 id="first-launch">First launch</h2>
<p>Revel is not yet signed with a publisher certificate, so your system warns you the first time.</p>
<ul><li><strong>Windows</strong>: on “Windows protected your PC”, click “More info”, then “Run anyway”.</li><li><strong>macOS</strong>: open the <code>.dmg</code> and drag Revel to Applications. If macOS refuses to open it, go to System Settings › Privacy &amp; Security and click “Open Anyway” next to the message about Revel (macOS 14 or older: right-click Revel › “Open”).</li><li><strong>Linux</strong>: make the AppImage executable (right-click › Properties › “Allow executing”, or <code>chmod +x Revel_*.AppImage</code>), then double-click it. On Ubuntu, if nothing happens, install FUSE 2 (<code>sudo apt install libfuse2t64</code> on 24.04 and later).</li></ul>
<h2 id="updates">Updates</h2>
<p>At each start, Revel looks for a newer version. When one exists, a <strong>Version x.y.z</strong> button appears at the top right; <strong>Settings › Updates</strong> installs it and restarts Revel. Each update is checked against its signature before it is installed.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/app-updates.webp" alt="Revel settings, Updates: installed version, Receive pre-releases, Check for updates" width="1600" height="647" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Settings › Updates. <strong>Receive pre-releases</strong> also offers test versions.</figcaption></figure>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>The interface speaks 15 languages: Settings › General › Language.</p></aside>
