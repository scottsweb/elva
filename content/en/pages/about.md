---
title: About
tags: _search
seo:
  description: A multilingual, clean, green, 11ty starter theme. elva provides solid foundations for your next web project and a built in CMS for managing content.
eleventyNavigation:
  key: about
  title: About
  order: 1
---

A multilingual, clean, green, [11ty starter theme](https://www.11ty.dev/docs/starter/). [elva](https://github.com/scottsweb/elva) provides solid foundations for your next web project and a built in CMS ([Front Matter CMS](https://frontmatter.codes/)) for managing content. You are currently viewing the demo site which also contains a [little documentation]({{ "/documentation/" | locale_url }}) to help get you started. Head over to [GitHub to make feature requests, pull requests and report issues](https://github.com/scottsweb/elva/issues).

![Screenshot of elva in VSCodium and the browser.](/assets/img/screenshots.png "elva uses Front Matter CMS for easy content management")

Features include:

### Performance things

* Optimised CSS, JS and HTML
* Responsive images that support lazy loading and modern formats (avif, webp)
* [Critical CSS](https://github.com/11ty/eleventy-plugin-bundle) using 11ty bundle
* Support for the [Photon CDN](https://developer.wordpress.com/docs/photon/) (can be turned on via settings)

### Accessibility things

* [Multilingual](https://www.11ty.dev/docs/plugins/i18n/)
* Dark / light mode
* Skip link and ARIA hints

### Standards things

* [RSS feed]({{ "/feed/feed.xml" | locale_url }}) with XSLT styles
* [JSON feed]({{ "/feed/feed.json" | locale_url }})
* [Sitemap](/sitemap.xml)
* [Web manifest for PWAs]({{ "/site.webmanifest" | locale_url }})
* [humans.txt](/humans.txt)
* [robots.txt](/robots.txt)
* Discourage [AI bots](https://github.com/ai-robots-txt/ai.robots.txt/)

### Other things

* [Comprehensive documentation](/documentation/)
* [A CLI](/documentation/setup/) for managing languages, setup and common tasks (`npx elva`). Installed as part of the [elva-plugin](https://github.com/scottsweb/elva-plugin)
* [Search API](https://elva.scott.ee/api/search.json) (see `dist/api/search.json`) with [example implementation](https://elva.scott.ee/404). Any content tagged `_search` will appear in the search index
* [Front Matter CMS](https://frontmatter.codes/)
* Open graph image generation (dev server must be running)
* Draft support
* [Syntax highlighting](https://www.11ty.dev/docs/plugins/syntaxhighlight/)
* [Simplified embeds for YouTube, Vimeo etc](https://github.com/gfscott/eleventy-plugin-embed-everything)
* Plenty of helpful filters and functions ([see plugin](https://github.com/scottsweb/elva-plugin/tree/main/elva/filters))
* [Alpine.js](https://alpinejs.dev/)
* [Eleventy Fetch](https://www.11ty.dev/docs/plugins/fetch/)
* [Eleventy Navigation](https://www.11ty.dev/docs/plugins/navigation/)