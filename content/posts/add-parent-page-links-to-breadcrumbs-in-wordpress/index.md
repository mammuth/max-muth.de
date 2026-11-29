+++
date = '2013-09-17'
title = 'Add Parent-Page links to Breadcrumbs in WordPress'
description = "Add a parent-page link to your WordPress theme's breadcrumbs with a few lines of PHP."
author = "Max Muth"
tags = ['wordpress', 'archive']
+++

{{< archived note="Written for the 2013 ElegantThemes *Foxy* theme. Modern WordPress themes and SEO plugins usually handle parent pages in breadcrumbs out of the box." >}}

I like working with parent and child pages, since it gives a better overview in your backend, as well as pushing SEO by defining dependencies between your pages.

Many WordPress themes are using breadcrumbs as a kind of navigation and overview for the page visitor. These breadcrumbs rarely **link to parent pages**, so I found a way to make a breadcrumb appear like this:

![Breadcrumbs](Breadcrumbs.png)

I edited the file `theme/includes/breadcrumbs.php` of my **[ElegantThemes Foxy](https://www.elegantthemes.com/gallery/foxy/)** theme – I don't know whether this will work with other themes as well as with ET themes.

### HowTo:

Locate the line looking similar to this:

```php
<a class="breadcrumbs_home" href="<?php echo esc_url( home_url() ); ?>"><?php esc_html_e('Home','Foxy') ?></a> <span class="raquo">»</span>
```

This adds the Home link as well as a little arrow between the different links in our breadcrumb (`.raquo`).

After this line the ET breadcrumb should look like this: *Home >*

Now we want to add the parent page link. BUT… of course we only want to link it when there is one 😉

```php
<?php if ($post->post_parent) {
```

If there is one – let's detect its name and permalink:

```php
$parent_link = get_permalink($post->post_parent);
$parent_title = get_the_title($post->post_parent); ?>
```

Next just add a link to the breadcrumb and finally also the next arrow (the one between parent and child page):

```php
<a id="bread_parent_link" href="<?php echo $parent_link; ?>"><?php echo $parent_title; ?></a>
<span class="raquo">»</span>
<?php } ?>
```

**That's it! Now our ElegantThemes breadcrumbs show parent pages!**
