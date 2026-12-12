---
title: "Images, video and icons"
slug: "images"
order: 10
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Add media, describe it, and choose what a click on it does."
seo:
  title: "Images, video and icons — Revel manual"
  description: "Add media, describe it, and choose what a click on it does."
sections:
  - id: "images"
    title: "Images"
  - id: "video-lottie-and-documents"
    title: "Video, Lottie and documents"
  - id: "on-click"
    title: "On click"
  - id: "icons"
    title: "Icons"
related:
  - "interactive"
  - "styles-panel"
---
<h2 id="images">Images</h2>
<ol><li>Add an <strong>Image</strong>, then <strong>Choose an image</strong> in <strong>Styles</strong>.</li><li>Import your files in <strong>Media</strong> (drag and drop). Revel makes light images for each screen (AVIF, WebP) when the site is published.</li><li>Write an <strong>alternative text</strong>: it describes the image to people who cannot see it, and it is the caption when the image is enlarged.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/media.webp" alt="The Media panel: online images, fonts and media files" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Media lists the site's files. <strong>Copy into the site</strong> downloads images still linked online (template photos).</figcaption></figure>
<h2 id="video-lottie-and-documents">Video, Lottie and documents</h2>
<p><strong>Videos</strong>, <strong>Lottie animations</strong> (<code>.json</code> or <code>.lottie</code>) and documents are added the same way. In <strong>Media</strong>, a video shows a frame and its length; its play button plays it on the spot without sound. Its details play it with sound (<kbd>Space</kbd> to play or pause, <kbd>←</kbd> <kbd>→</kbd> to move by 5 seconds) and give its length, size and format. A <strong>Video</strong> element also plays YouTube or Vimeo.</p>
<h2 id="on-click">On click</h2>
<p>In <strong>Styles</strong>, an image or a video has an <strong>On click</strong> setting:</p>
<ul><li><strong>Enlarge</strong> shows it large over the page, closed with <kbd>Esc</kbd>, a click beside it or ×. It grows from its place (<strong>Zoom</strong>), fades in or appears at once; the backdrop color is yours. <strong>Gallery</strong> lets visitors go through the other enlarged media of the same section with the arrows, the <kbd>←</kbd> <kbd>→</kbd> keys or a swipe, with the caption and the counter (“3 / 9”).</li><li><strong>Open the file</strong> opens it at its largest size in a new tab.</li><li><strong>Link</strong> puts it in a link whose address you then set.</li></ul>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/image-onclick.webp" alt="Styles of an image: Function Image or Reveal, Media on hover, then On click with its Action menu" width="590" height="1400" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>An image's <strong>On click</strong> section. The pictures of this manual open the same way: click one.</figcaption></figure>
<p>A <strong>Hover reveal</strong> (an image's <strong>Function</strong>: <strong>Reveal</strong>) shows a second image on hover, a sketch then the finished work: entirely, up to the pointer or around it.</p>
<h2 id="icons">Icons</h2>
<p>In <strong>Styles</strong>, <strong>Library</strong> chooses where icons come from: Revel's own, Lucide, or other libraries added in Settings › <strong>Icon libraries</strong> (Tabler, Phosphor, Heroicons, Feather in one click, or any public GitHub repository of SVG files). Search by name; the chosen icon is copied into your site, so the site never depends on the library.</p>
