---
title: The anatomy of elva
date: 2026-06-12
tags:
  - tag5
  - tag6
---

elva is built from two layers: `1.` the plugin (shared configuration and tooling) and `1.` the starter theme (your content, theme, and configuration). It's useful to understand how these two pieces fit together:

## Folder structure

``` bash
my-site/
├── .eleventy.js            # 11ty configuration
├── content/
│   ├── _data/              # data files
│   │   ├── settings.json   # static site settings
│   │   ├── locales.json    # language configuration
│   │   ├── types.json      # collection definitions
│   │   ├── stopwords/      # per-language stopwords
│   │   └── translations/   # per-language translations
│   ├── en/                 # language content folders
│   │   ├── posts/
│   │   └── pages/
│   ├── assets/             # images, SVGs, etc.
├── elva/                   # local overrides (optional!)
│   ├── filters/
│   ├── plugins/
│   ├── shortcodes/
│   ├── templates/
│   └── transforms/
├── themes/
│   └── default/            # your theme
└── node_modules/
    └── elva-plugin/        # the plugin
```

elva (the theme and plugin) has been carefully constructed to cleanly separate content, presentation and configuration.

## elva-plugin

[The plugin](https://github.com/scottsweb/elva-plugin) provides shared configuration and tooling. It is the engine that powers your elva site.

### What's included

- **Image processing** — responsive images with `eleventy-img` (AVIF, WebP, SVG)
- **Embeds** — YouTube, Vimeo, Twitter, Instagram, TikTok, Spotify, etc via `eleventy-embed-everything`.
- **CSS/JS/HTML minification** — via LightningCSS, Terser, minify-html
- **Markdown extensions** — insert, mark, subscript, superscript, anchor links, attributes, image captions, TOC
- **Filters** — cdnify, dates, language, readingtime, shuffle, sortby, tagged, translate, where, and more
- **Virtual templates** — RSS feeds, JSON feeds, sitemaps, robots.txt, web manifest, search API, blogroll
- **Draft support** — drafts excluded in production
- **SEO descriptions** — auto-generated from page content
- **SVG shortcode** — inline SVGs with accessibility attributes
- **Navigation** — `eleventy-navigation` integration

The plugin comes installed and configured with this elva starter, but if you wish to install `elva-plugin` into another project, see the [plugin readme](https://github.com/scottsweb/elva-plugin).

## Data files

### settings.json

The main configuration file. Controls theme settings, virtual templates, plugins, image formats, embeds, and more. Here is an example:

``` json
{
  "theme": "default",
  "cdn": false,
  "toc": [2, 3],
  "templates": ["robots", "sitemap", "manifest", "blogroll", "search", "feed"],
  "plugins": [
    "rss",
    "render",
    "anchors",
    "syntaxhighlight",
    "embeds",
    "markdown-ins",
    "markdown-mark",
    "markdown-sub",
    "markdown-sup",
    "markdown-anchor",
    "markdown-attrs",
    "markdown-figures",
    "markdown-toc"
  ],
  "norobots": true,
  "images": {
    "widths": [300, 600, 1200, 2400, "auto"],
    "formats": ["avif", "webp", "svg", "auto"]
  },
  "embeds": {
    "use": [
      "twitter",
      "youtube",
      "vimeo",
      "instagram",
      "tiktok",
      "openstreetmap",
      "ted",
      "soundcloud",
      "spotify"
    ]
  }
}
```

### locales.json

Defines languages, their display names, and which one is the default. At least one locale is required. Learn how to [manage languages](/documentation/adding-additional-languages/).

### types.json

Defines collections (posts, pages, projects, etc.) and their settings. Does this collection need an RSS feed? Should it be searchable? Learn how to [manage collections](/documentation/collections/).

### translations/*

Per-language translation files. Learn more about [managing translations](/documentation/translations/).

### stopwords/*

Per-language stopword lists used for search. Each language file contains a JSON array of words to exclude from search results.

### Computed settings

Static configuration lives in `settings.json`. Calculated values that depend logic (URL, production/staging detection) go in `.eleventy.js` via `addGlobalData('settings', {...})`. The plugin merges the two together into a single settings object.

## Local overrides

Drop files into an `elva/` folder at your project root to shadow the plugin's defaults:

``` bash
my-site/
├── elva/
│   ├── filters/
│   │   └── wherearr.js     # overrides the plugin's filter
│   └── templates/
│       └── sitemap.njk     # overrides the plugin's template
```

The plugin checks `elva/` first for filters, plugins, templates, shortcodes, and transforms — falling back to its own versions if no override exists. This lets you customise individual files without forking the entire plugin.

You can also define new filters, plugins, templates, shortcodes and transforms in the same folders and they will be auto-loaded for you.

### Watching virtual templates

11ty doesn't watch [virtual templates](https://www.11ty.dev/docs/virtual-templates/) (templates registered via `addTemplate`). If you override plugin templates in your `elva/templates/` folder and want hot-reload, add:

```js
eleventyConfig.addWatchTarget('./elva/templates/*', { resetConfig: true });
```

To your `.eleventy.js` file.

## Keeping packages up to date

If you fork this project on GitHub, [Dependabot](https://docs.github.com/en/code-security/dependabot) will keep `elva-plugin` and other dependencies up to date. Dependabot will automatically open pull requests when new versions are available. This is the recommended way to stay current with plugin updates without manual intervention.

Now lets look at [setting up your project](/documentation/setup/).