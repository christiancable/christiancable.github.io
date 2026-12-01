---
layout: app
shorttitle: Support
appnav: diffdaffer
appcss: /css/diffdaffer.css
app: DiffDaffer
icon: /apps/diffdaffer/images/icon.png
description: "Help and support for DiffDaffer, a Mac app that compares files, folders and long API responses."
navorder: 1
title: Help and Support
permalink: /apps/diffdaffer/
---
<p class="definition"><dfn>diff·daf·fer</dfn> <span class="pron">/ˈdɪfˌdæfə/</span> <i>noun</i><br>A Mac app that shows what changed between two long texts, files, folders or API responses, and lets you easily share the result with your friends and colleagues.</p>

DiffDaffer is diff with a GUI and opinions. It was built for one job programmers do far too often: staring at two long API responses and asking "what actually changed?" Turn on Compare as JSON and key order and whitespace stop being noise. What's left is every real change, by path:

<pre class="diff" role="img" aria-label="An example: the price of order 8812 changed from 2.50 to 2.75"><span class="same">  &quot;id&quot;: 8812,</span>
<span class="removed">&minus; &quot;price&quot;: 2.50,</span>
<span class="added">+ &quot;price&quot;: 2.75,</span>
<span class="same">  &quot;quantity&quot;: 3</span>
<span class="path">$.orders[id=8812].price · 2.50 → 2.75</span></pre>

<figure class="screenshot"><a href="/apps/diffdaffer/images/json-compare-light.png"><picture><source srcset="/apps/diffdaffer/images/json-compare-dark.png" media="(prefers-color-scheme: dark)"><img src="/apps/diffdaffer/images/json-compare-light.png" width="1600" height="1066" alt="DiffDaffer's window comparing two JSON responses as JSON: a price changed from 1.5 to 1.75 and a requestId changed, both listed by path on the right, and an array in a different order isn't counted as a change." loading="lazy"></picture></a><figcaption>Two API responses, compared as JSON. Two real changes, listed by path; the reordered array isn't one. Click for full size.</figcaption></figure>

## Help

Found a bug, or a diff that looks wrong? Email me at [christiancable@gmail.com](mailto:christiancable@gmail.com?subject=DiffDaffer). Steps to reproduce get you bonus points; two small files that show it get you my eternal gratitude. DiffDaffer is a one-person project, so a reply may take a day or two. **Help › DiffDaffer Help** in the app documents every command, and each one has a keyboard shortcut.

### How do I compare files or folders?

However you like:

- **Pick them:** File › Open Original… (⌘O) and Open Changed… (⌥⌘O), or the Open File… button above each side. For folders, File › Compare Folders… (⇧⌘O).
- **Drag and drop:** a file onto each side, or a folder onto each side of the Folders page. Or drop two of either onto the Dock icon.
- **Open them from Finder:** select two files or two folders, Control-click, and choose Services › Compare in DiffDaffer.

Comparing folders lists every file that changed, was added or was removed. Double-click one to see its diff.

### Where does History live?

On your Mac, and nowhere else. Don't want it? Turn it off in **Settings › General**.

## Privacy

No account, no telemetry, no network entitlement. Your API responses never leave your Mac. The details are in the [privacy policy](privacy/).
