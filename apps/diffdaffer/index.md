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
<p class="definition"><dfn>diff·daf·fer</dfn> <span class="pron">/ˈdɪfˌdæfə/</span> <i>noun</i><br>A Mac app that shows exactly what changed between two texts, two files or two folders, built for easily comparing long texts and API responses, and sharing them with your friends and colleagues.</p>

DiffDaffer is diff with a GUI and opinions. It was built for one job programmers do far too often: staring at two long API responses and asking "what actually changed?" Turn on Compare as JSON and key order and whitespace stop being noise. What's left is every real change, by path:

<pre class="diff" role="img" aria-label="An example: the price of order 8812 changed from 2.50 to 2.75"><span class="same">  &quot;id&quot;: 8812,</span>
<span class="removed">&minus; &quot;price&quot;: 2.50,</span>
<span class="added">+ &quot;price&quot;: 2.75,</span>
<span class="same">  &quot;quantity&quot;: 3</span>
<span class="path">$.orders[id=8812].price · 2.50 → 2.75</span></pre>

## Help

Found a bug, or a diff that looks wrong? Email me at [christiancable@gmail.com](mailto:christiancable@gmail.com?subject=DiffDaffer). Steps to reproduce get you bonus points; two small files that show it get you my eternal gratitude. DiffDaffer is a one-person project, so a reply may take a day or two. **Help › DiffDaffer Help** in the app documents every command, and each one has a keyboard shortcut.

### Why does DiffDaffer ask where a file is?

The App Sandbox: DiffDaffer can only open files and folders you've chosen. History keeps a security-scoped bookmark to each one, so it follows them when you move or rename them. If a file was deleted, sent to the Bin, or lives on a disk that isn't mounted, there's nothing to follow, so DiffDaffer asks: **Choose…** to point it at the file, or **Remove from History**.

### How do I compare two files from Finder?

Select both, Control-click, and choose **Services › Compare in DiffDaffer**. Dropping them on DiffDaffer's window or its Dock icon works too.

### Where does History live?

On your Mac, in DiffDaffer's container: `~/Library/Containers/com.christiancable.diffdaffer`. It's a SwiftData store, and nothing syncs anywhere. Don't want it? **Settings › General** turns it off.

## Privacy

No account, no telemetry, no network entitlement. Your API responses never leave your Mac. The details are in the [privacy policy](privacy/).
