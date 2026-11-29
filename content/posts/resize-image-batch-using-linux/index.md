+++
date = '2013-07-19'
title = 'Resize Image Batch using Linux'
description = 'Shrink a whole folder of images on Linux with a one-line ImageMagick loop.'
author = "Max Muth"
tags = ['linux', 'archive']
+++

{{< archived note="With ImageMagick 7, `convert` is deprecated — use `magick` instead." >}}

It's kind of horrible to have multiple pictures in much too large size or similar.

In Linux there is a little (well ~12 MB…) sneaky tool called **imagemagick** that helps out here a lot.

It can rotate, resize, convert formats, change (JPEG) compression level, and even apply some effects!

Install:

```bash
sudo apt-get install imagemagick
```

For example I changed the size of a dozen pictures (to ease the upload to WordPress) using the following batch command:

```bash
for file in *.JPG; do convert "$file" -resize 900x675 "small-$file"; done
```

It's really handy and you should check it out!

A more accurate tutorial can be found here: <https://www.howtogeek.com/109369/how-to-quickly-resize-convert-modify-images-from-the-linux-terminal/>
