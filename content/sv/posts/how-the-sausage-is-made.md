---
title: Elvas anatomi
seo:
  slug: hur-korven-tillverkas
date: 2026-06-12
tags:
  - tag5
  - tag6
---

Elva är byggt av två lager: `1.` pluginet (delad konfiguration och verktyg) och `1.` starttemat (ditt innehåll, tema och konfiguration). Det är bra att förstå hur dessa två delar passar ihop:

## Mappstruktur

``` bash
my-site/
├── .eleventy.js            # 11ty-konfiguration
├── content/
│   ├── _data/              # datafiler
│   │   ├── settings.json   # inställningar för den statiska webbplatsen
│   │   ├── locales.json    # språkkonfiguration
│   │   ├── types.json      # definitioner av samlingar
│   │   ├── stopwords/      # stoppord (språkspecifika)
│   │   └── translations/   # översättningar (språkspecifika)
│   ├── en/                 # mappar för innehåll per språk
│   │   ├── posts/
│   │   └── pages/
│   ├── assets/             # bilder, SVG-filer, etc.
├── elva/                   # lokala överskrivningar (valfritt!)
│   ├── filters/
│   ├── plugins/
│   ├── shortcodes/
│   ├── templates/
│   └── transforms/
├── themes/
│   └── default/            # ditt tema
└── node_modules/
    └── elva-plugin/        # insticksprogrammet
```

elva (temat och pluginet) har noggrant konstruerats för att tydligt separera innehåll, presentation och konfiguration.

## elva-plugin

[Pluginet](https://github.com/scottsweb/elva-plugin) tillhandahåller delad konfiguration och verktyg. Det är motorn som driver din Elva-webbplats.

### Vad som ingår

- **Bildbehandling** — responsiva bilder med `eleventy-img` (AVIF, WebP, SVG)
- **Inbäddningar** — YouTube, Vimeo, Twitter, Instagram, TikTok, Spotify, etc. via `eleventy-embed-everything`.
- **CSS/JS/HTML-minifiering** — via LightningCSS, Terser, minify-html
- **Markdown-tillägg** — infoga, markera, subskript, superskript, ankarlänkar, attribut, bildtexter, innehållsförteckning
- **Filter** — cdnify, datum, språk, läsningstid, blanda, sortera efter, taggat, översätt, var och mer
- **Virtuella mallar** — RSS-flöden, JSON-flöden, webbplatskartor, robots.txt, webbmanifest, sök-API, blogglista
- **Utkaststöd** — utkast exkluderas i produktion
- **SEO-beskrivningar** — automatiskt genererade från sidinnehåll
- **SVG-shortcode** — inline SVG:er med tillgänglighetsattribut
- **Navigering** — `eleventy-navigation`-integration

Pluginet levereras installerat och konfigurerat med denna elva-startare, men om du vill installera `elva-plugin` i ett annat projekt, se [plugin readme](https://github.com/scottsweb/elva-plugin).

## Datafiler

### settings.json

Huvudkonfigurationsfilen. Kontrollerar temainställningar, virtuella mallar, plugin, bildformat, inbäddningar med mera. Här är ett exempel:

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

Definierar språk, deras visningsnamn och vilket som är standard. Minst en språkinställning krävs. Lär dig hur du [hanterar språk](/sv/dokumentation/sprakhantering/).

### types.json

Definierar samlingar (inlägg, sidor, projekt etc.) och deras inställningar. Behöver denna samling ett RSS-flöde? Ska den vara sökbar? Lär dig hur du [hanterar samlingar](/sv/dokumentation/samlingar/).

### translations/*

Översättningsfiler per språk. Läs mer om [hantera översättningar](/sv/dokumentation/oversattningar/).

### stopwords/*

Stoppordslistor per språk som används för sökning. Varje språkfil innehåller en JSON-matris med ord som ska exkluderas från sökresultaten.

### Beräknade inställningar

Statisk konfiguration finns i `settings.json`. Beräknade värden som är beroende av logik (URL, produktions-/stagingdetektering) placeras i `.eleventy.js` via `addGlobalData('settings', {...})`. Pluginet sammanfogar de två till ett enda inställningsobjekt.

## Lokala åsidosättningar

Släpp filer i en `elva/`-mapp i din projektrot för att skugga pluginets standardinställningar:

``` bash
my-site/
├── elva/
│   ├── filters/
│   │   └── wherearr.js     # åsidosätter pluginens filter
│   └── templates/
│       └── sitemap.njk     # åsidosätter pluginens mall
```

Pluginet kontrollerar `elva/` först för filter, plugin, mallar, kortkoder och transformationer — och återgår till sina egna versioner om ingen åsidosättning finns. Detta låter dig anpassa enskilda filer utan att förgrena hela pluginet.

Du kan också definiera nya filter, plugin, mallar, kortkoder och transformationer i samma mappar och de kommer att laddas automatiskt för dig.

### Bevakning av virtuella mallar

11ty bevakar inte [virtuella mallar](https://www.11ty.dev/docs/virtual-templates/) (mallar som registrerats via `addTemplate`). Om du åsidosätter mallar från ett plugin i din mapp `elva/templates/` och vill ha automatisk uppdatering (hot-reload), lägg till följande:

```js
eleventyConfig.addWatchTarget('./elva/templates/*', { resetConfig: true });
```

Till din `.eleventy.js`-fil.

## Hålla paket uppdaterade

Om du skapar en fork av det här projektet på GitHub kommer [Dependabot](https://docs.github.com/en/code-security/dependabot) att hålla `elva-plugin` och andra beroenden uppdaterade. Dependabot skapar automatiskt pull requests när nya versioner finns tillgängliga. Detta är det rekommenderade sättet att hålla sig uppdaterad med plugin-versioner utan manuella ingrepp.

Låt oss nu titta på hur du [ställer in ditt projekt](/sv/dokumentation/installningar/).