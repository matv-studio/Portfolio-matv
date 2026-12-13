---
layout: "app--manual-revel"
app: "revel"
title: "Images, video and icons"
slug: "revel-manual-images"
topic: "images"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 12
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Add and manage media, crop images, play videos, show 3D models and icons, enlarge on click."
seo:
  title: "Images, video and icons — Revel manual"
  description: "Add and manage media, crop images, play videos, show 3D models and icons, enlarge on click."
sections:
  - id: "add-an-image"
    title: "Add an image"
  - id: "crop-or-frame-an-image"
    title: "Crop or frame an image"
  - id: "manage-your-media"
    title: "Manage your media"
  - id: "add-a-video"
    title: "Add a video"
  - id: "add-a-lottie-animation-or-a-3d-model"
    title: "Add a Lottie animation or a 3D model"
  - id: "add-an-icon"
    title: "Add an icon"
  - id: "enlarge-an-image-on-click"
    title: "Enlarge an image on click"
  - id: "reveal-a-second-image-on-hover"
    title: "Reveal a second image on hover"
related:
  - "revel-manual-interactive"
  - "revel-manual-lists"
  - "revel-manual-styles-panel"
---
<h2 id="add-an-image">Add an image</h2>
<ol><li><strong>Insert</strong> › <strong>Media</strong> › <strong>Image</strong>.</li><li>In <strong>Styles</strong>, click the image tile, then pick an image in <strong>Choose an image</strong>, or <strong>Import assets</strong> to add files from your computer.</li><li>Write the <strong>Alternative text</strong>: what the image shows, read to people who cannot see it and shown as the caption when the image is enlarged.</li></ol>
<p>Dragging an image from <strong>Media</strong> onto the page also adds it.</p>
<h2 id="crop-or-frame-an-image">Crop or frame an image</h2>
<ol><li>Double-click the image tile in <strong>Styles</strong> (<strong>Crop image</strong>).</li><li>Drag to place the image, scroll to zoom, or set <strong>Zoom</strong> and <strong>Focal point</strong>; <strong>Apply</strong>. The file is not changed.</li></ol>
<p><strong>Size</strong> › <strong>Aspect ratio</strong> (Square, Wide…) and <strong>Fit</strong> (Fill, Fit) shape the frame on each screen.</p>
<h2 id="manage-your-media">Manage your media</h2>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/media.webp" alt="The Media panel" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Assets › Media: the site's files, by folder.</figcaption></figure>
<ul><li><strong>Import</strong>: drop files on the panel, right-click › <strong>Import files…</strong>, or <strong>Paste from clipboard</strong>.</li><li><strong>Sort</strong>: right-click › <strong>New folder</strong>, then drag files into it.</li><li><strong>Replace a file everywhere</strong>: open its <strong>Details</strong> › <strong>Replace</strong>: every page that uses it follows.</li><li><strong>Find unused files</strong>: right-click › <strong>Show unused only</strong>, then <strong>Delete</strong>. Deleted files go to the site's <code>.revel/corbeille</code> folder, where they can be recovered.</li></ul>
<p>Revel publishes light versions of each image (AVIF, WebP, several sizes). For an image that must keep its exact quality, turn on <strong>Do not optimize</strong> in its details.</p>
<h2 id="add-a-video">Add a video</h2>
<ol><li><strong>Insert</strong> › <strong>Media</strong> › <strong>Video</strong>.</li><li>At the top of Styles, choose the <strong>Function</strong>: <strong>Video</strong> (a file played in the page), <strong>Player</strong> (YouTube, Vimeo or a site video started by pressing a cover image) or <strong>Hover</strong> (the video of the hovered item of a list).</li><li>Choose the file or paste the address, then the <strong>Poster image</strong>, <strong>Autoplay (muted)</strong>, <strong>Loop</strong> and <strong>Playback controls</strong>.</li></ol>
<p>With <strong>Player</strong>, <strong>Style</strong> chooses the look of the controls: <strong>Native</strong>, <strong>Minimal</strong> or <strong>Cinema</strong>; <strong>Advanced</strong> sets the accent color, the buttons shown and when they hide.</p>
<h2 id="add-a-lottie-animation-or-a-3d-model">Add a Lottie animation or a 3D model</h2>
<ul><li><strong>Insert</strong> › <strong>Media</strong> › <strong>Lottie</strong>: choose the <code>.json</code> or <code>.lottie</code> file, then <strong>Playback</strong> (On screen, On hover, On press, On scroll), <strong>Speed</strong> and <strong>Loop</strong>.</li><li><strong>Insert</strong> › <strong>Media</strong> › <strong>3D model</strong>: choose a GLB or glTF file (or a Marmoset <code>.mview</code> scene). Turn the model in the canvas, then <strong>Use this view</strong>; set <strong>Visitors can rotate</strong>, <strong>Auto-rotate</strong>, <strong>Lighting</strong> and the <strong>Buttons</strong> shown.</li></ul>
<h2 id="add-an-icon">Add an icon</h2>
<ol><li><strong>Insert</strong> › <strong>Media</strong> › <strong>Icon</strong>.</li><li>In <strong>Styles</strong>, choose the <strong>Library</strong> (Revel, Lucide or one you added), then <strong>Search icons</strong> and click one. It takes the text color.</li></ol>
<p>Your own SVG files: <strong>Import SVG icons</strong>. More libraries (Tabler, Phosphor, Heroicons…): Revel settings › <strong>Icon libraries</strong>.</p>
<h2 id="enlarge-an-image-on-click">Enlarge an image on click</h2>
<ol><li>Select the image (or video). In <strong>Styles</strong>, open <strong>On click</strong> and choose <strong>Enlarge</strong>.</li><li><strong>Opening</strong>: <strong>Zoom</strong> (grows from its place), <strong>Fade</strong> or <strong>None</strong>; pick the backdrop color.</li><li><strong>Browse</strong> › <strong>Gallery</strong> lets visitors go through the other enlarged media of the section; add the <strong>Caption</strong> and the <strong>Counter</strong> (“3 / 9”).</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/image-onclick.webp" alt="On click settings of an image" width="590" height="1400" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Styles › On click.</figcaption></figure>
<p><strong>Open the file</strong> opens it full size in a new tab; <strong>Link</strong> puts it in a link.</p>
<h2 id="reveal-a-second-image-on-hover">Reveal a second image on hover</h2>
<ol><li>Select an image and set its <strong>Function</strong> to <strong>Reveal</strong>.</li><li>Choose the <strong>Bottom image</strong> and the <strong>Revealed image</strong>.</li><li><strong>Reveal</strong>: <strong>Fade</strong> (entirely), <strong>Wipe</strong> (up to the pointer) or <strong>Spotlight</strong> (around the pointer).</li></ol>
