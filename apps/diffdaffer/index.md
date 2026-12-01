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
DiffDaffer shows what changed between two texts, two files or two folders. It was made for long API responses: with Compare as JSON on, key order and spacing don't count as changes, and every change is listed by its path.

<pre class="diff" role="img" aria-label="An example: the price of order 8812 changed from 2.50 to 2.75"><span class="same">  &quot;id&quot;: 8812,</span>
<span class="removed">&minus; &quot;price&quot;: 2.50,</span>
<span class="added">+ &quot;price&quot;: 2.75,</span>
<span class="same">  &quot;quantity&quot;: 3</span>
<span class="path">$.orders[id=8812].price · 2.50 → 2.75</span></pre>

## Help

Something not working, or a diff that looks wrong? Email me at [christiancable@gmail.com](mailto:christiancable@gmail.com?subject=DiffDaffer) and I'll get back to you. DiffDaffer is made by one person, so it may take a day or two. **Help › DiffDaffer Help** in the app covers every command.

### Why does DiffDaffer ask where a file is?

DiffDaffer only opens the files and folders you choose. History remembers them, and finds them again if you move or rename them. If one was deleted or put in the Bin, or its disk isn't connected, DiffDaffer asks: **Choose…** to pick it, or **Remove from History**.

### How do I compare two files from Finder?

Select both, Control-click, and choose **Services › Compare in DiffDaffer**. You can also drop them on DiffDaffer's window or its Dock icon.

### Where is my History kept?

On your Mac, inside DiffDaffer's own folder: `~/Library/Containers/com.christiancable.diffdaffer`. Turn it off in **Settings › General**.

### Is there a command-line tool?

Not in this version: it comes in a later one.

## Privacy

DiffDaffer collects no data and never goes online. Read the [privacy policy](privacy/).
