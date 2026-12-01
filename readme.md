![elva logo](https://scott.ee/images/elva.png)

# elva

* Status: ✅ Active
* Contributors: [@scott](https://toot.scott.ee/@scott)
* Description: A multilingual, clean, green 11ty starter theme.
* Author: [Scott Evans](https://scott.ee)
* Author URI: [https://scott.ee](https://scott.ee)

## About

A multilingual, clean, green, [11ty starter theme](https://www.11ty.dev/docs/starter/). elva provides solid foundations for your next web project and a built in CMS ([Front Matter CMS](https://frontmatter.codes/)) for managing content. [Try the demo!](https://elva.scott.ee/)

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

* [RSS feed](https://www.11ty.dev/docs/plugins/rss/) with XSLT styles
* [JSON feeds](https://elva.scott.ee/feed/feed.json)
* [Sitemap](https://elva.scott.ee/sitemap.xml)
* [Web manifest for PWAs](https://elva.scott.ee/site.webmanifest)
* [humans.txt](https://elva.scott.ee/humans.txt) 
* [robots.txt](https://elva.scott.ee/robots.txt)
* Discourage [AI bots](https://github.com/ai-robots-txt/ai.robots.txt/)

### Other things

* [Comprehensive documentation](https://elva.scott.ee/documentation/)
* [A CLI](https://elva.scott.ee/documentation/setup/) for managing languages, setup and common tasks (`npx elva`). Installed as part of the [elva-plugin](https://github.com/scottsweb/elva-plugin)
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

### Still to come:

- [ ] A fancy default theme
- [ ] Accessible tooltip component
- [ ] Images — Size presets (full width, half etc that set the sizes attribute automatically)
- [ ] Profile verification / .well-known support for the Fediverse and Nostr ([1](https://implicit.computer/blog/activitypub-1/))
- [ ] [Language redirect based on browser setting](https://gitlab.com/florent_tassy/polyglot-tech-blog/-/blob/main/src/js/redirect.js) ([1](https://github.com/madrilene/eleventy-i18n/blob/main/netlify.toml))
- [ ] Cleaner language selector
- [ ] Pagination examples
- [ ] Front Matter CMS — [More helpful scripts](https://frontmatter.codes/docs/custom-actions#creating-a-media-script)
- [ ] [twtxt feeds](https://indieweb.org/twtxt) ([1](https://twtxt.readthedocs.io))

## Getting Started

Make a directory and navigate to it:

```
mkdir my-site-name
cd my-site-name
```

Clone this repository:

```
git clone https://github.com/scottsweb/elva.git .
```

Install dependencies:

```
npm install
```

Run Eleventy for site development. View the site at `http://localhost:8080`:

```
npm run dev
```

Generate a production-ready build to the `dist` folder (you will need to set the `URL` environment variable too e.g `URL=https://example.com`):

```
export URL=https://example.com && npm run build:prod
```

You can also set the environment variables `NODE_ENV=production` and `URL=https://example.com` in your hosting control panel and use `npm run build` as with previous versions of elva.

To use [Front Matter CMS](https://frontmatter.codes/), install [VSCodium](https://vscodium.com/) or [Visual Studio Code](https://code.visualstudio.com/) and enable the extension (if it doesn't enable automatically). It will open each time you launch your project.

For next steps, [see the documentation](https://elva.scott.ee/documentation/).

## Personalisation Checklist

- [ ] In `.eleventy.js` you'll see some dynamic settings for `url`, `isProduction` and `isStaging` (under `Computed Settings`). Make sure these environment variables are set in staging and production and tweak as necessary. You must set at `URL` environment variable for production builds to work properly as certain meta tags and the CDN require a full domain.
- [ ] [Configure your site settings](https://elva.scott.ee/documentation/setup/) with `npx elva setup site`
- [ ] [Configure site languages via the CLI](https://elva.scott.ee/documentation/adding-additional-languages/) `npx elva`, under the `Languages` sub-menu
- [ ] Set your own default images, icons and favicon by replacing the images in `/content/assets/img/` 
- [ ] [Add your content](https://elva.scott.ee/documentation/content/) — it's easiest to do this with Front Matter CMS which exposes [all front matter](https://elva.scott.ee/documentation/frontmatter/) in the UI
- [ ] [Add additional translations using the CLI](https://elva.scott.ee/documentation/translations/)
- [ ] Design your site by customising the CSS (`/themes/default/css/`), layouts (`/themes/default/_layouts/`) and includes (`/themes/default/_includes/`)... or duplicate the default theme using `npx elva setup new-theme`. You can also manually set the theme in `/content/_data/settings.json` to the name of your theme folder. We also have support changing this in the cli `npx elva setup theme`.
- [ ] Setup a custom template for your open graph images (`/themes/{theme}/_layouts/opengraph-preview.njk`)

### Optional

- [ ] Set your preferred image sizes and formats in `content/_data/settings.json` under `images.widths` and `images.formats`
- [ ] If you add more front matter, you may wish to edit `.frontmatter/frontmatter.json / .frontmatter/config/content/pagefodlers/*.json` to add [Front Matter CMS](https://frontmatter.codes/) support
- [ ] Use [Eleventy Fetch](https://www.11ty.dev/docs/plugins/fetch/) to grab some API data
- [ ] If you enable Photon CDN support [familiarise yourself with these limitations](https://jetpack.com/support/site-accelerator/#limitations)
- [ ] [Enable build caching for your host](https://developers.cloudflare.com/pages/configuration/build-caching/)
 
## CLI

You can use the CLI to manage languages and content directly from the command line. Start with `npx elva`. The CLI defaults to an interactive menu, but you can also use shortcuts for common tasks.

### Command Shortcuts

#### Setup Commands 

- `npx elva setup site` - Setup the basic site settings for a new project
- `npx elva setup theme` - Choose the theme you wish to use
- `npx elva setup new-theme` - Create a new theme by duplicating the default theme
- `npx elva setup delete-default-content` - Delete all the default content that ships with elva

#### Language Commands

- `npx elva language add` - Add a new language
- `npx elva language remove` - Remove an existing language
- `npx elva language list` - List all languages
- `npx elva language default` - Change the default language

#### Content Commands

- `npx elva content add` - Add new content
- `npx elva content remove` - Remove existing content
- `npx elva content import` - Import content from WordPress etc
- `npx elva content regenerate` - Regenerate all open graph images

#### Blogroll Commands

- `npx elva blogroll list` - List all blogroll entries
- `npx elva blogroll add` - Add a new blogroll entry
- `npx elva blogroll remove` - Remove blogroll entries

#### Collections Commands

- `npx elva collections list` - List all collections
- `npx elva collections add` - Add a new collection
- `npx elva collections remove` - Remove a collection
- `npx elva collections edit` - Edit a collection
- `npx elva sync-collections` - Sync the `collection.11tydata.js` template to all collections

#### Translation Commands

- `npx elva translations add` - Add a new translation
- `npx elva translations remove` - Remove a translation
- `npx elva translations sync` - Sync missing keys from the default language to other locales

## Major Updates

### 4.5.0

The core of elva has been extracted into a separate [elva-plugin](https://github.com/scottsweb/elva-plugin) package. This means less code to navigate in the starter, and you'll automatically get updates and fixes whenever the plugin is updated — no need to manually sync or rebase.

### 4.0.0

With 4, you'll find a a new command line interface (documented above). This should make getting started and managing languages much easier. There is also a new search index you can use to build a custom search component, an example can be seen on the 404 page.

### 3.0.0

As of version 3.0 of elva, there are now separate folders for `/themes`, your sites `/content` and elva related stuff `/elva`. The idea is to make upgrades of elva simpler by seperating frequently changed things (the theme and content) from the guts of the project. Hopefully this is helpful, but please open an issue if you would like to see further improvements made. 
