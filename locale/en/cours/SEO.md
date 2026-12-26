---
schema_version: 1
uid: 01M02EX5C7GMFM8A7M4G3EAPQW
titre: SEO
aliases:
- Référencement naturel
type: cours
statut: actif
para: ressource
domaines:
- enseignement
- communication
themes:
- marketing
- referencement
- seo
- developpement-web
resume: 'Comprehensive course on modern natural search engine optimization: how search engines work, editorial strategy, on-page and technical SEO, indexing, performance, structured data, popularity, measurement, and visibility in generative search features.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-09
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C7BG2HNVQYHHEH1VE8
empreinte_source: db9b22a7fc925c3f3791845b4e47f798
---
# Search Engine Optimization — SEO

> [!abstract] Objective
> Make a site discoverable, understandable, and trustworthy for search engines and generative answers (AI Overviews, AI Mode): fundamentals, search intent, content, technical SEO, performance, structured data, measurement, and audit.

See also: [[HTML]], [[HTTP]], [[Javascript]], [[LLM]].

> [!NOTE]
> This course is updated for the state of the Web and Google Search as of August 2026. SEO evolves continuously: sustainable principles are distinguished from features likely to change rapidly.

**SEO** (*Search Engine Optimization*, or organic search ranking) encompasses methods to improve a content's **discoverability**, **understandability**, **indexability**, and **visibility** in search engines.

Modern SEO does not involve "tricking the algorithm" or keyword stuffing. It primarily involves:

- publishing genuinely useful content for a defined audience;
- making that content accessible to search engines;
- providing consistent technical architecture and signals;
- delivering a good user experience;
- building real reputation and authority;
- measuring results and fixing issues;
- adhering to search engines' anti-spam policies.

Search engine optimization now encompasses multiple result types:

- standard web links;
- rich results;
- images and videos;
- local results;
- products;
- news;
- excerpts and direct answers;
- search features using generative AI, particularly **AI Overviews** and **AI Mode** on Google.

---

## Table of Contents

1. [[#1. SEO Fundamentals]]
2. [[#2. How a Search Engine Works]]
3. [[#3. SEO Strategy and Search Intent]]
4. [[#4. On-Page SEO and Content]]
5. [[#5. Site Architecture and Internal Linking]]
6. [[#6. Technical SEO: Crawling, Indexing, and Canonicalization]]
7. [[#7. Performance, user experience, and Core Web Vitals]]
8. [[#8. SEO for JavaScript and modern web applications]]
9. [[#9. Structured data and appearance in results]]
10. [[#10. Off-page SEO, links, and reputation]]
11. [[#11. Local, international, and e-commerce SEO]]
12. [[#12. SEO, Generative AI, AI Overviews, and AI Mode]]
13. [[#13. Measurement, Tools, and Metrics]]
14. [[#14. SEO Audit Methodology]]
15. [[#15. URL Migrations and Changes]]
16. [[#16. Spam, Common Errors, and Practices to Avoid]]
17. [[#17. Practical Case: Building an SEO Strategy]]
18. [[#18. Operational Checklist]]
19. [[#19. Conclusion]]
20. [[#20. Sources and References]]

---

# 1. SEO Fundamentals

## 1.1 Definition

SEO aims to improve a site's presence in the **non-paid** results of search engines.

It's important to distinguish between:

| Term | Meaning | Example |
|---|---|---|
| **SEO** | Organic search ranking | Optimizing a page for a query |
| **SEA** | Search engine advertising | Google Ads, Microsoft Advertising |
| **SEM** | Marketing actions related to search engines | SEO + SEA in common usage |
| **SMO** | Social media optimization | LinkedIn, Mastodon, Instagram, etc. |

SEO traffic is not truly "free": while a click acquisition typically doesn't involve payment to the search engine, content, technical setup, tools, and human effort all have costs.

## 1.2 The Three Core Pillars

SEO can be grouped into three complementary categories.

### Technical

The search engine must be able to:

1. discover URLs;
2. crawl them;
3. retrieve their important resources;
4. understand and render the content;
5. determine canonical URLs;
6. index useful pages.

### Content

The page must:

- address a real intent;
- be clear and structured;
- provide unique value;
- be up-to-date when relevant to the topic;
- explicitly state its authors, sources, and context when doing so improves trust.

### Popularity and Reputation

The Web is a graph. Links, citations, and mentions help discover content and assess its importance or reputation.

> [!IMPORTANT]
> Popularity is not reduced to the number of backlinks. A small number of genuinely relevant editorial links can be far more useful than a large volume of artificial links.

## 1.3 What SEO Does Not Guarantee

Even a technically perfect page that complies with recommendations:

- is not guaranteed to be crawled immediately;
- is not guaranteed to be indexed;
- is not guaranteed to achieve a specific ranking;
- is not guaranteed to receive a rich result;
- is not guaranteed to be cited by an AI feature.

Search engines select results based on the query, context, competition, perceived quality, and numerous other signals.

## 1.4 A User-Centered Discipline

A simple decision rule is:

> "Does this change make the page more useful, understandable, or accessible for the user?"

If an action has no other justification than supposed algorithm manipulation, it is generally fragile in the long term.

---

# 2. How a Search Engine Works

The exact workings of a search engine are proprietary, but we can distinguish five conceptual steps.

```text
Découverte -> Exploration -> Rendu -> Indexation -> Classement / diffusion
```

## 2.1 URL Discovery

A search engine discovers URLs, for example, through:

- HTML links;
- XML sitemaps;
- already known URLs;
- redirects;
- feeds or other engine-specific sources.

A simple HTML link remains the most robust form:

```html
<a href="/documentation/seo">Cours de SEO</a>
```

## 2.2 Crawling

A robot like **Googlebot** downloads accessible resources on the Web.

Crawling depends on factors including:

- server availability;
- `robots.txt`;
- the number and quality of discovered URLs;
- the estimated usefulness of re-crawling them;
- the site's ability to respond correctly.

On very large sites, the term **crawl budget** (*crawl budget*) is sometimes used. For a well-designed small site, this issue is generally secondary.

## 2.3 Rendering

For a simple page, the received HTML already contains the content.

For a JavaScript application, the engine may need to:

1. download the HTML document;
2. download the JavaScript and required resources;
3. execute the code;
4. analyze the resulting DOM.

JavaScript rendering adds complexity and can delay or prevent the discovery of certain content if the application is poorly designed.

## 2.4 Indexing

Indexing involves analyzing and storing information about a page:

- main text;
- language;
- headings;
- images;
- links;
- structured data;
- relationships with other URLs;
- canonical page;
- quality or spam signals.

A crawled page is therefore not necessarily indexed.

## 2.5 Ranking and Delivery

When a search is performed, the engine must identify documents likely to answer the query, then order them.

Ranking systems aim to assess:

- relevance to the query;
- quality and usefulness of the content;
- geographic or linguistic context;
- freshness when required by the query;
- authority or reputation of sources;
- overall user experience provided by the page.

There is no public formula of the type:

```text
score = 30 % mots-clés + 20 % backlinks + 10 % vitesse + ...
```

Lists of "200 ranking factors" should therefore be approached with caution.

## 2.6 Search Engines

### Google

Google dominates numerous markets and has an ecosystem that includes Search, Images, Maps, Discover, Shopping, and generative features.

### Microsoft Bing

Bing is Microsoft's search engine and powers or contributes to various search products and services.

### DuckDuckGo

DuckDuckGo particularly emphasizes privacy protection and relies on multiple sources to generate its results.

### Baidu, Naver, and Other Regional Search Engines

An international strategy must account for the actual search engine used in the target country. Practices and available tools are not necessarily identical to those of Google.

---

# 3. SEO Strategy and Search Intent

## 3.1 Start with Users, Not Just Keywords

An SEO strategy begins with understanding:

- who is searching;
- what problem that person is trying to solve;
- where in their journey they are;
- what form of response would be most helpful.

Example: The following queries all refer to the same product but express different needs.

```text
chaussures randonnée
meilleures chaussures randonnée pluie
chaussures randonnée gore-tex homme 44
réparer semelle chaussure randonnée
```

## 3.2 Search Intent

Four main intents are often distinguished.

| Intent | Goal | Example |
|---|---|---|
| Informational | To learn | `how does a sitemap work` |
| Navigational | To find a specific site | `github documentation` |
| Commercial | To compare before deciding | `best python hosting` |
| Transactional | To take action | `buy ssd 4 tb` |

A single query can combine multiple intents.

## 3.3 Topic and Query Research

Useful sources include:

- Search Console;
- engine suggestions and related searches;
- user conversations;
- customer support;
- internal documentation;
- third-party SEO tools;
- analysis of actual results displayed for a query.

Keyword research serves to understand demand. It should not lead to creating artificial pages for every syntactic variation.

## 3.4 Group by Topic

Rather than:

```text
/page/chaussure-randonnee
/page/chaussures-randonnee
/page/chaussure-de-randonnee
/page/meilleure-chaussure-randonnee
```

it is often possible to create a strong resource that properly covers the main need and its sub-questions.

## 3.5 Analyze the SERP

The results page itself provides insight into what the engine considers useful:

- articles;
- category pages;
- product pages;
- videos;
- local maps;
- images;
- rich results;
- generative features.

The goal is not to copy competitors but to understand the expected format and then provide greater value.

## 3.6 Prioritize

An SEO opportunity can be evaluated, for example, based on:

```text
Priorité ≈ valeur métier × demande × adéquation × probabilité de réussite / coût
```

This is not a Google ranking formula: it is an internal decision-making tool.

---

# 4. On-Page SEO and Content

## 4.1 Main Content

A page should quickly address its main topic and then develop necessary elements.

Good content may include:

- explanations;
- original data;
- examples;
- demonstrations;
- case studies;
- comparisons;
- images or videos;
- references to primary sources.

Length is not an end in itself. A 300-word response can be better than a 3,000-word text filled with repetition.

## 4.2 People-First Content

Content designed first for the user:

- has an identifiable audience;
- demonstrates real knowledge of the topic;
- answers the stated question;
- avoids paragraphs added solely for "SEO purposes";
- allows the reader to act or understand after reading.

## 4.3 E-E-A-T

**E-E-A-T** stands for:

- **Experience**: concrete experience;
- **Expertise**: competence;
- **Authoritativeness**: legitimacy / authority;
- **Trustworthiness**: reliability.

> [!IMPORTANT]
> E-E-A-T is not a single "ranking factor" with a public SEO score. It is a framework used, among other things, in quality guidelines and helpful for thinking about the trust placed in content.

Reliability is particularly important for **YMYL** (*Your Money or Your Life*) topics that may affect, for example:

- health;
- safety;
- finances;
- rights;
- societal well-being.

For these topics, it is especially useful to clearly present:

- the author;
- their relevant expertise;
- the update date;
- sources;
- limitations or uncertainties.

## 4.4 HTML Title

The `<title>` describes the page content:

```html
<title>Comprendre robots.txt : règles et exemples | Exemple</title>
```

Best practices:

- a page-specific title;
- descriptive and understandable;
- avoid keyword stuffing;
- avoid identical titles across all pages.

Google may generate the **title link** displayed in results from multiple signals and is not required to display the exact `<title>` provided.

## 4.5 Meta Description

```html
<meta
  name="description"
  content="Comprendre le rôle de robots.txt, ses limites et les erreurs courantes avec des exemples pratiques."
>
```

The meta description:

- can be used as a snippet in results;
- helps present the page;
- is not a guarantee of the displayed snippet;
- should not be treated as a magic ranking button.

The engine may generate a different snippet from the page content based on the query.

## 4.6 H1 to H6 Headings

Example:

```html
<h1>Guide du référencement technique</h1>
<h2>Exploration</h2>
<h3>robots.txt</h3>
<h3>Sitemaps</h3>
<h2>Indexation</h2>
```

Headings are primarily used to structure the document for readers and assistive technologies.

Avoid:

- using a heading solely for visual size;
- an incomprehensible hierarchy;
- dozens of headings repeating the same phrase.

## 4.7 URLs

A URL should be stable, easy to understand, and as durable as possible.

Prefer:

```text
https://example.org/guides/seo-technique
```

over:

```text
https://example.org/index.php?id=4827&cat=12&session=abc
```

Parameters are not prohibited, but unnecessary combinations producing many equivalent URLs should be avoided.

## 4.8 Images

Example:

```html
<img
  src="/images/schema-crawl-indexation.webp"
  alt="Étapes entre exploration, rendu et indexation d'une page"
  width="1200"
  height="700"
>
```

The `alt` attribute must describe the image when it provides useful information.

A purely decorative image may use:

```html
alt=""
```

Additionally:

- properly compress images;
- use appropriate dimensions;
- specify `width` and `height` to prevent layout shifts;
- use modern formats when relevant;
- avoid placing essential information solely within an image.

## 4.9 Content Freshness

Not all content requires a recent date.

A mathematical definition may remain correct for decades, while a course on an API or regulation should be regularly verified.

Artificially updating a date without modifying the content does not improve its quality.

## 4.10 Duplicate Content

Duplication is not automatically a penalty. It becomes problematic when:

- many URLs represent the same content;
- signals are split across multiple URLs;
- crawling is wasted;
- users do not know which version to use.

Canonicalization, redirects, and a consistent architecture help consolidate variants.

---

# 5. Site Architecture and Internal Linking

## 5.1 A Understandable Architecture

A simple organization facilitates usage and exploration.

```text
/
├── cours/
│   ├── web/
│   ├── python/
│   └── securite/
├── articles/
└── a-propos/
```

An important page should generally not be accessible only via an internal search form.

## 5.2 Internal Linking

Internal links:

- allow users to navigate;
- help robots discover pages;
- convey context;
- reveal the site structure.

Prefer:

```html
<a href="/cours/http">cours sur HTTP</a>
```

over:

```html
<a href="/cours/http">cliquez ici</a>
```

when context allows.

## 5.3 Orphan Pages

An **orphan page** is not linked to any other relevant page on the site.

It may be:

- difficult to discover;
- poorly contextualized;
- forgotten during updates.

An internal crawl helps identify them by comparing:

- sitemap URLs;
- URLs known by Analytics/Search Console;
- URLs found via internal links.

## 5.4 Depth

The depth corresponds to the number of clicks required from a major entry page.

There is no universal rule "all pages within three clicks," but a strategically buried deep page deserves justification.

## 5.5 Pagination and Lazy Loading

An interface can load elements progressively, but the engine must be able to discover persistent URLs corresponding to content to index.

A JavaScript button that never creates discoverable URLs can prevent full catalog discovery.

---

# 6. Technical SEO: Crawling, Indexing, and Canonicalization

## 6.1 HTTP Status Codes

Status codes carry significant meaning.

| Code | Meaning | Common SEO Usage |
|---:|---|---|
| `200` | Success | Valid page |
| `301` | Permanent redirect | Permanently moved URL |
| `302` | Temporary redirect | Temporary move |
| `307` | Temporary redirect preserving method | Appropriate HTTP case |
| `308` | Permanent redirect preserving method | Permanent alternative |
| `404` | Resource not found | Non-existent URL |
| `410` | Resource gone | Intentional deletion |
| `429` | Too many requests | Temporary limitation |
| `5xx` | Server error | Server-side issue |

Test:

```bash
curl -I https://example.org/page
```

## 6.2 `robots.txt`

The file is typically placed at the root:

```text
https://example.org/robots.txt
```

Example:

```text
User-agent: *
Disallow: /admin/
Disallow: /recherche-interne/

Sitemap: https://example.org/sitemap.xml
```

> [!WARNING]
> `robots.txt` primarily controls **crawling**, not indexing. A blocked URL may still be known and potentially appear without detailed content if other pages link to it.

Never use `robots.txt` to protect confidential information. Use proper authentication and access controls instead.

## 6.3 `noindex`

To request that a page not be indexed:

```html
<meta name="robots" content="noindex">
```

Or via HTTP:

```http
X-Robots-Tag: noindex
```

The robot must be able to crawl the page to see the directive. Blocking the URL simultaneously in `robots.txt` can prevent the engine from reading `noindex`.

## 6.4 `nofollow`

Example:

```html
<a href="https://example.net" rel="nofollow">Lien</a>
```

For advertising or sponsored links:

```html
rel="sponsored"
```

For certain user-generated content:

```html
rel="ugc"
```

These attributes serve to qualify the relationship with the target, particularly when a link should not be interpreted as a standard editorial recommendation.

## 6.5 XML Sitemap

Minimal example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.org/</loc>
    <lastmod>2026-08-29</lastmod>
  </url>
  <url>
    <loc>https://example.org/cours/seo</loc>
    <lastmod>2026-08-29</lastmod>
  </url>
</urlset>
```

A sitemap should primarily contain the **canonical URLs you wish to be indexed**.

For Google, a sitemap file is limited to:
- **50,000 URLs**;
- **50 MB uncompressed**.

Beyond that, use multiple sitemaps and optionally a sitemap index.

> [!NOTE]
> A sitemap facilitates discovery and conveys signals. It does not guarantee indexing.

## 6.6 Canonical URLs

Example:

```html
<link rel="canonical" href="https://example.org/produits/clavier">
```

Canonicalization allows signaling the preferred version among very similar URLs.

Example:

```text
/produits/clavier
/produits/clavier?utm_source=newsletter
/produits/clavier?sort=popularite
```

The `rel="canonical"` is a **signal**, not an absolute instruction. The engine may choose another URL if it receives conflicting signals.

Best practices:
- Self-referential canonical on the main page;
- Internal links pointing to the canonical URL;
- Sitemap consistent with canonicals;
- Redirect if a variant should no longer exist;
- Do not use `robots.txt` as a canonicalization mechanism.

## 6.7 Redirects

For a permanent move:

```text
ancienne URL -> 301/308 -> nouvelle URL
```

Avoid chains:

```text
A -> B -> C -> D
```

Prefer:

```text
A -> D
B -> D
C -> D
```

A redirect should point to a genuinely equivalent destination, not automatically to the homepage.

## 6.8 404 Pages

A good 404 page:
- Returns a genuine `404` status;
- Explains that the resource is missing;
- Offers useful navigation;
- Does not masquerade as a valid page with a `200`.

The last case is sometimes called a **soft 404**.

## 6.9 HTTPS

HTTPS is essential for modern web security.

After migrating from HTTP → HTTPS:

- redirect all old URLs;
- use HTTPS URLs in internal links;
- update canonical and sitemap;
- check for mixed content;
- keep certificates and TLS configuration up to date.

See also [[HTTP]].

## 6.10 Internationalization and `hreflang`

Example:

```html
<link rel="alternate" hreflang="fr" href="https://example.org/fr/guide">
<link rel="alternate" hreflang="en" href="https://example.org/en/guide">
<link rel="alternate" hreflang="x-default" href="https://example.org/guide">
```

Annotations must be consistent and reciprocal.

`hreflang` does not replace proper canonicalization.

---

# 7. Performance, user experience, and Core Web Vitals

## 7.1 Performance and SEO

Performance is important first because it affects the user:

- perceived speed;
- ability to interact;
- page stability;
- conversion;
- accessibility on mobile and slow networks.

Performance does not replace content relevance.

## 7.2 Core Web Vitals

The three main metrics are:

| Metric | Measurement | Good level |
|---|---|---:|
| **LCP** | display of the main visible element | `<= 2.5 s` |
| **INP** | interactivity responsiveness | `<= 200 ms` |
| **CLS** | visual stability | `<= 0.1` |

Thresholds are evaluated based on real user experience, typically at the **75th percentile**.

### LCP — Largest Contentful Paint

To improve LCP:

- reduce server delay;
- do not delay the main resource;
- optimize hero images;
- avoid unnecessary render-blocking dependencies;
- use cache and CDN when relevant.

### INP — Interaction to Next Paint

To improve INP:

- reduce long JavaScript tasks;
- split work;
- limit third-party scripts;
- avoid highly costly handlers;
- do not unnecessarily block the main thread.

### CLS — Cumulative Layout Shift

To improve CLS:

- reserve space for images and videos;
- avoid inserting blocks above already displayed content;
- manage font loading;
- size ads and embeds appropriately.

## 7.3 Field data and lab data

It's important to distinguish:

- **field data**: measurements from real users;
- **lab data**: reproducible simulation in a controlled environment.

Typical tools:

- Chrome User Experience Report;
- Search Console;
- PageSpeed Insights;
- Lighthouse;
- RUM tools (*Real User Monitoring*).

## 7.4 Mobile

Google uses a **mobile-first** approach to indexing.

Important content and metadata must therefore be available on the mobile version.

A quality mobile interface implies, among other things:

- readable text;
- usable clickable elements;
- consistent navigation;
- main content not truncated;
- acceptable performance.

---

# 8. SEO for JavaScript and modern web applications

See also [[Javascript]].

## 8.1 Google can execute JavaScript, but...

Google uses a Chromium-based rendering engine and can process many JavaScript sites.

This does not mean all architectures are equivalent.

A JavaScript application adds risks:

- content missing from initial HTML;
- APIs unavailable during rendering;
- blocked resources;
- JavaScript errors;
- non-explorable links;
- inconsistent metadata;
- higher rendering cost.

## 8.2 SSR, SSG, and CSR

| Mode | Principle | SEO |
|---|---|---|
| **SSR** | HTML generated on the server at request time | robust for indexable content |
| **SSG** | HTML pre-generated | robust and performant for stable content |
| **CSR** | primarily rendered in the browser | possible, but more complex |

It's not necessary to abandon a SPA, but it's important to ensure that essential content and navigation are effectively accessible to the engine.

## 8.3 Explorable links

Prefer:

```html
<a href="/produits/42">Produit 42</a>
```

Avoid as the sole navigation mechanism:

```html
<span onclick="openProduct(42)">Produit 42</span>
```

## 8.4 Metadata

In a client-side application, verify for each indexable route:

- `<title>` ;
- meta description ;
- canonical ;
- meta robots ;
- structured data ;
- HTTP status or equivalent server behavior.

## 8.5 Test what the engine receives

Use, for example:

- URL inspection in Search Console;
- server-side HTML rendering;
- browser without JavaScript to understand dependencies;
- server logs;
- crawl tools capable of rendering JavaScript.

---

# 9. Structured data and appearance in results

## 9.1 What are structured data for?

Structured data explicitly describe entities and their properties.

Google relies on **Schema.org** for certain rich features.

Examples of types:

- `Article`;
- `BreadcrumbList`;
- `Product`;
- `Organization`;
- `LocalBusiness`;
- `VideoObject`;
- `Recipe`.

## 9.2 JSON-LD

Example:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Comprendre le SEO technique",
  "datePublished": "2026-08-29",
  "dateModified": "2026-08-29",
  "author": {
    "@type": "Person",
    "name": "Michaël Launay"
  }
}
</script>
```

The markup must match the actual visible content and comply with the rules of the relevant type.

> [!IMPORTANT]
> Valid structured data makes a page **eligible** for certain rich presentations. It does not guarantee that a rich result will be displayed.

## 9.3 Breadcrumb

Visible example:

```text
Accueil > Cours > Web > SEO
```

A breadcrumb helps:

- the user;
- understanding the structure;
- internal navigation.

It can also be accompanied by an appropriate `BreadcrumbList` markup.

## 9.4 Snippets and preview control

Directives allow controlling certain snippets:

```html
<meta name="robots" content="max-snippet:120">
```

or:

```html
<meta name="robots" content="nosnippet">
```

To exclude only a fragment from a snippet:

```html
<span data-nosnippet>Texte à ne pas utiliser dans le snippet</span>
```

These controls also affect how content is used in certain AI-based search features.

---

# 10. Off-page SEO, links, and reputation

## 10.1 Backlinks

A backlink is a link from another site.

Good links are typically obtained because the target:

- is a source;
- provides data;
- offers a tool;
- publishes useful analysis;
- deserves to be recommended.

## 10.2 Link quality

You can examine:

- topical relevance;
- editorial context;
- quality of the source page;
- naturalness of the link;
- real traffic or audience;
- position of the link in the document;
- anchor text.

A link is not "good" solely because a third-party tool assigns it a high score.

## 10.3 DA, DR, and similar metrics

**Domain Authority**, **Domain Rating**, and other scores are metrics created by third-party companies.

> [!WARNING]
> They are not internal Google metrics and do not directly constitute Google ranking factors.

They can be useful for approximately comparing link profiles, but should not become an end in itself.

## 10.4 Healthy link acquisition

Sustainable methods:

- original studies or data;
- open-source software or resources;
- reference documentation;
- legitimate editorial partnerships;
- press relations;
- conferences;
- expert contributions;
- fixing broken links when a real replacement resource exists.

## 10.5 Paid links

An advertising link must be properly labeled, for example:

```html
<a href="https://sponsor.example" rel="sponsored">Partenaire</a>
```

Buying or selling links to manipulate rankings violates Google's spam policies.

## 10.6 Disavow links

Disavowing is not a routine maintenance tool to use out of fear of every unusual backlink.

The priority is to avoid creating or buying artificial link schemes yourself.

---

# 11. Local, international, and e-commerce SEO

## 11.1 Local SEO

For a local business, important elements include:

- a complete and up-to-date business listing;
- consistent name, address, and phone number;
- hours;
- relevant category;
- authentic reviews;
- genuinely useful local pages;
- relevant structured data when applicable.

Avoid creating hundreds of nearly identical pages for each city without real local value.

## 11.2 International

An international strategy must clearly define:

- languages;
- target countries;
- URL structure;
- translations;
- `hreflang` annotations;
- management of similar regional content.

Possible structure examples:

```text
example.fr/
example.com/fr/
fr.example.com/
```

No structure can replace high-quality translation and localization.

## 11.3 E-commerce

For a store:

- navigable categories;
- unique product pages;
- stable URLs;
- properly managed variants;
- `Product` data when conforming;
- consistent pricing and availability;
- controlled pagination and filters;
- high-quality images;
- Merchant Center when relevant.

## 11.4 Faceted Navigation

Filters can generate a large number of URLs:

```text
?couleur=noir
?taille=42
?couleur=noir&taille=42
?tri=prix
...
```

It is necessary to determine which combinations:

- genuinely meet user demand;
- should be exploratory;
- should be indexable;
- should have a dedicated canonical URL.

A poor strategy can create a practically infinite URL space.

---

# 12. SEO, Generative AI, AI Overviews, and AI Mode

## 12.1 SEO Has Not Disappeared

The arrival of generative responses transforms the search interface, but fundamentals remain essential.

In 2026, Google explicitly states that good SEO practices still apply to generative features such as:

- **AI Overviews**;
- **AI Mode**.

To be eligible as a source, a page must notably be:

- indexed;
- eligible for display in Search with a snippet;
- technically accessible according to standard rules.

There is no required Schema.org markup specifically for "entering AI Overviews."

## 12.2 AEO and GEO

The following terms are used in the industry:

- **AEO**: *Answer Engine Optimization*;
- **GEO**: *Generative Engine Optimization*.

They can be useful for naming business concerns, but Google considers that optimization of its generative experiences relies on the same foundations as SEO.

Therefore, be wary of "GEO hack" promises or secret files supposedly guaranteeing a citation.

## 12.3 How Generative Features Find Sources

Google describes, among other things:

- **RAG** (*Retrieval-Augmented Generation*) mechanisms;
- **query fan-out**, where the system runs multiple related searches to process a complex question.

Practical consequence: a useful page does not need to repeat verbatim all possible variations of a query.

Instead, it should:

- clearly cover its topic;
- provide distinctive information;
- be well-structured;
- present verifiable facts;
- offer high-quality media when relevant.

See also [[RAG]].

## 12.4 Non-Generative Content

With generative models, reproducing a summary already available everywhere adds little value.

More distinctive content can offer:

- a real experience;
- an original measurement;
- a corpus or dataset;
- an investigation;
- tests;
- expert analysis;
- a tool;
- a reproducible comparison;
- first-hand documentation.

## 12.5 AI-Generated Content

Google does not consider a text automatically spam simply because an AI participated in its creation.

The problem arises when automation is primarily used to produce large-scale content that is:

- not original;
- of little use;
- intended to manipulate results.

A good use of AI can include:

- research assistance;
- structuring;
- rephrasing;
- extraction;
- translation with oversight;
- generating drafts later verified and enriched.

Editorial responsibility remains human or organizational: facts must be verified.

## 12.6 Controlling Usage in Search Features

Classic snippet controls remain relevant:

- `nosnippet`;
- `data-nosnippet`;
- `max-snippet`;
- `noindex`.

Google distinguishes these from **Google-Extended** controls, which relate to certain uses of training and grounding in other Google systems and do not constitute the Google Search control mechanism itself.

## 12.7 Measuring Generative Visibility

In 2026, Google began offering specific reports in Search Console on visibility within generative search features, such as AI Overviews and AI Mode, in addition to general performance data.

To measure impact, observe:

- impressions;
- clicks;
- conversions;
- post-click engagement;
- queries;
- destination pages;
- before/after changes in SERP.

Do not limit yourself to raw traffic: a decrease in click count can sometimes coexist with an improvement in conversion rate or visit quality.

## 12.8 AI Agents and the Web

Agents can perform tasks for their users:

- compare offers;
- prepare a purchase;
- book;
- gather information;
- interact with interfaces.

Basic best practices remain:

- accessible content;
- reliable and up-to-date information;
- clear technical structure;
- consistent product/local data;
- understandable and secure interfaces.

---

# 13. Measurement, Tools, and Metrics

## 13.1 Google Search Console

Search Console allows tracking of:

- clicks;
- impressions;
- CTR;
- average position;
- queries;
- pages;
- countries and devices;
- indexing status;
- sitemaps;
- Core Web Vitals;
- rich results;
- manual actions and security issues as reported.

## 13.2 Google Analytics and Analytics Tools

An analytics tool measures what happens **after arrival on the site**.

- sessions;
- events;
- conversions;
- revenue;
- engagement;
- user journeys.

Search Console and Analytics therefore answer different questions, and their numbers do not necessarily need to match.

## 13.3 Server Logs

Logs allow you to see what was actually requested from the server.

Simplified example:

```text
66.249.x.x - - [29/Aug/2026:10:42:31 +0200] "GET /cours/seo HTTP/2" 200 18452
```

You can analyze:

- crawl frequency;
- errors;
- redirects;
- highly explored resources;
- unnecessary URLs;
- behavior of declared robots.

Note: The User-Agent alone is not always sufficient to prove a robot's identity.

## 13.4 Crawl Tools

Examples:

- Screaming Frog SEO Spider;
- Sitebulb;
- internal crawlers;
- custom scripts.

They help detect:

- broken links;
- redirects;
- missing or duplicated titles;
- canonicals;
- depth;
- orphan pages;
- robots directives;
- structured data.

## 13.5 Third-Party Tools

Ahrefs, Semrush, Moz, and others can provide:

- keyword estimates;
- competitive visibility;
- known backlinks;
- position tracking;
- audits.

Their numbers are estimates based on their own databases. No third-party tool knows Google's internal algorithms exactly.

## 13.6 Relevant KPIs

A good KPI depends on the objective.

### Editorial Site

- impressions;
- clicks;
- returning readers;
- sign-ups;
- reading depth.

### E-commerce

- organic revenue;
- transactions;
- margin;
- conversion rate;
- visibility of strategic categories.

### SaaS

- demo requests;
- trials;
- sign-ups;
- activation;
- attributable revenue.

> [!IMPORTANT]
> "Being first on Google" is not a sufficient business goal. A query may generate many impressions without generating real value.

## 13.7 CTR and Average Position

CTR varies depending on:

- query;
- position;
- result type;
- brand;
- presence of ads;
- videos, maps, or rich results;
- generative features.

Therefore, it is important to avoid using a universal "position -> CTR" curve as an absolute truth.

---

# 14. SEO Audit Methodology

An audit should result in **prioritized actions**, not a list of hundreds of warnings without context.

## 14.1 Step 1 — Understand the Site

Identify:

- business objectives;
- audiences;
- technologies;
- history;
- markets;
- strategic pages;
- legal or technical constraints.

## 14.2 Step 2 — Explore the Site

Collect:

- URLs;
- HTTP status codes;
- depth;
- internal incoming links;
- titles;
- descriptions;
- H1s;
- canonicals;
- indexability;
- page sizes;
- pagination;
- hreflang;
- structured data.

## 14.3 Step 3 — Verify Indexation

Compare:

```text
URL théoriques
URL crawlables
URL du sitemap
URL indexables
URL effectivement indexées
URL qui reçoivent des impressions
```

Discrepancies are often highly informative.

## 14.4 Step 4 — Inspect the Technical Aspects

Verify:

- `robots.txt`;
- sitemaps;
- canonicals;
- redirects;
- HTTP/HTTPS;
- server errors;
- JavaScript rendering;
- performance;
- mobile responsiveness;
- 404 pages;
- facets;
- pagination.

## 14.5 Step 5 — Audit the Content

For each group of pages:

- Is the intent satisfied?
- Is the content unique?
- Is expertise or experience demonstrated?
- Is the information up to date?
- Is the page too weak or artificial?
- Is there potential cannibalization?
- Is internal linking sufficient?

## 14.6 Step 6 — Analyze Search Queries

Search Console can help identify:

- pages with high impressions but low CTR;
- queries showing growth;
- sudden drops;
- content revealing unexpected queries;
- pages close to the first page;
- differences by country or device.

## 14.7 Step 7 — Analyze Links and Reputation

Look for:

- important natural links;
- mentions;
- historically highly linked pages;
- old broken links after migration;
- potentially self-created artificial link schemes.

## 14.8 Step 8 — Prioritize

A simple matrix:

| Impact | Effort | Priority |
|---|---|---|
| High | Low | Immediate |
| High | High | Plan |
| Low | Low | Opportunistic |
| Low | High | Often Avoid |

Add the concept of **risk**: migrating 100,000 URLs does not carry the same level of risk as correcting a title.

## 14.9 Step 9 — Measure After Modification

Note:

- date;
- pages affected;
- hypothesis;
- expected metrics;
- comparison period.

This avoids arbitrarily attributing each variation to the most recent change made.

---

# 15. URL Migrations and Changes

Migrations are among the most risky SEO operations.

Examples:

- HTTP → HTTPS;
- domain change;
- CMS change;
- new framework;
- site structure reorganization;
- site merger.

## 15.1 Principle: Limit Simultaneous Changes

Whenever possible, do not change at the same time:

- domain;
- design;
- content;
- URLs;
- architecture;
- rendering engine.

The more variables there are, the harder it becomes to diagnose issues.

## 15.2 URL Mapping

Prepare a table:

```text
ancienne URL -> nouvelle URL
```

Every important page must have a logical destination.

Avoid:

```text
10 000 anciennes pages -> page d'accueil
```

## 15.3 Before Migration

Backup:

- full crawl;
- titles;
- canonicals;
- hreflang;
- status codes;
- sitemaps;
- traffic per URL;
- main queries;
- important backlinks.

## 15.4 After Migration

Check:

- redirects;
- absence of loops;
- absence of unnecessary chains;
- internal links;
- canonical;
- sitemap;
- indexability;
- logs;
- Search Console;
- traffic and conversions.

Keep redirects in place long enough: old links and bookmarks may continue to be used well after the migration.

---

# 16. Spam, Common Errors, and Practices to Avoid

## 16.1 Keyword Stuffing

Bad example:

```text
Notre agence SEO Lille est la meilleure agence SEO Lille pour votre SEO Lille...
```

The result is mediocre for the reader and may be considered an attempt at manipulation.

## 16.2 Low-value, large-scale content

Creating thousands of unoriginal pages primarily to capture queries poses a significant risk.

This can be produced:

- by generative AI;
- by templates;
- by machine translation;
- by assembling feeds;
- manually.

The production method is not the core issue: it's the manipulative goal and the lack of value.

## 16.3 Cloaking

**Cloaking** involves deliberately presenting substantially different content to search engines and users to manipulate results.

Do not confuse it with legitimate interface or accessibility adaptations.

## 16.4 Satellite Pages (*Doorway Pages*)

Example:

```text
/plombier-lille
/plombier-roubaix
/plombier-tourcoing
...
```

If all pages are nearly identical, without specific local information, solely created to redirect to the same service.

## 16.5 Link Networks and Purchased Links

Risky practices:

- link farms;
- PBNs intended to manipulate rankings;
- mass exchanges;
- artificially optimized anchors;
- sponsored articles not disclosed, solely to transmit ranking signals.

## 16.6 Site Reputation Abuse

Publishing third-party content primarily to exploit the reputation of a host domain, without sufficient editorial oversight or value, may fall under reputation abuse policies.

The fact that content is hosted on a powerful domain does not automatically make it legitimate.

## 16.7 Expired Domains

Purchasing an expired domain can be legitimate.

Abuse consists of leveraging its history or reputation primarily to manipulate rankings with irrelevant or low-value content.

## 16.8 "Domain Authority" as an Objective

Common mistake:

```text
Objectif : passer le DA de 42 à 50
```

Better:

```text
Objectif : obtenir des citations éditoriales de sources pertinentes et augmenter les conversions organiques sur nos pages stratégiques.
```

## 16.9 `robots.txt` to Hide a Secret

Incorrect:

```text
Disallow: /admin-secret/
```

The path is publicly visible in the file and not protected.

For a secret: use authentication, authorization, and server-side controls.

## 16.10 Obsession with a Perfect 100/100 Score

A perfect Lighthouse or SEO tool score is not a business objective.

Prioritize fixing what:

- blocks crawling;
- prevents indexing;
- severely degrades user experience;
- prevents users from finding information;
- affects important pages.

---

# 17. Practical Case: Building an SEO Strategy

Imagine a new site offering Python training.

## 17.1 Objective

Business objective:

> obtain qualified enrollments in advanced Python training.

## 17.2 Identify Target Audiences

Examples:

- beginner developers;
- experienced developers;
- technical leads;
- companies seeking internal training.

## 17.3 Map Needs

```text
Découverte
  -> qu'est-ce qu'un décorateur Python ?

Apprentissage
  -> tutoriel décorateurs Python

Comparaison
  -> formation Python avancée en ligne

Décision
  -> prix formation Python entreprise
```

## 17.4 Architecture

```text
/
├── formations/
│   ├── python-debutant/
│   ├── python-avance/
│   └── python-entreprise/
├── cours/
│   ├── decorateurs-python/
│   ├── async-python/
│   └── tests-python/
└── a-propos/
```

Educational articles can naturally link to training when relevant.

## 17.5 Content Production

Rather than 100 generic texts, produce:

- executable examples;
- benchmarks;
- exercises;
- Git repositories;
- explanations based on teaching experience;
- detailed corrections;
- comparisons between approaches.

## 17.6 Technical Setup

Before launch:

- HTTPS;
- sitemap;
- robots.txt;
- canonical tags;
- error pages;
- responsive design;
- Core Web Vitals;
- relevant structured data;
- Search Console;
- legal-compliant analytics.

## 17.7 Reputation Building

Examples:

- publish an open-source project;
- speak at a Python conference;
- contribute to documentation;
- produce an original study;
- be naturally cited by technical communities.

## 17.8 Measurement

Track:

- non-brand queries;
- enrollments;
- conversions by landing page;
- pages generating leads;
- evolution of strategic topics;
- indexing errors;
- visibility in standard and generative results.

---

# 18. Operational Checklist

## 18.1 Before Publishing a Page

- [ ] The user intent is clear.
- [ ] The content provides unique value.
- [ ] The `<title>` accurately describes the page.
- [ ] The H1 and subheadings structure the content.
- [ ] The meta description is useful.
- [ ] The URL is stable and readable.
- [ ] Important images have appropriate `alt` attributes.
- [ ] Important internal links are present.
- [ ] The page responds with `200`.
- [ ] It is not accidentally `noindex`.
- [ ] The canonical tag is consistent.
- [ ] Structured data matches the visible content.
- [ ] The page is mobile-friendly.
- [ ] Performance is acceptable.

## 18.2 For an entire site

- [ ] HTTPS is widely implemented.
- [ ] `robots.txt` is valid.
- [ ] Sitemaps contain only relevant URLs.
- [ ] Redirects are well-managed.
- [ ] 404 pages return a proper `404`.
- [ ] Facets do not create an infinite number of unnecessary URLs.
- [ ] Internal linking reflects site priorities.
- [ ] Strategic pages are not orphaned.
- [ ] Search Console is set up.
- [ ] Conversions are measurable.
- [ ] Server logs and errors are monitored.
- [ ] Important SEO changes are documented.

## 18.3 For a content update

- [ ] Facts are always accurate.
- [ ] Sources are always valid.
- [ ] Screenshots and examples match current versions.
- [ ] Broken links are fixed.
- [ ] The modification date is only updated if a real change was made.
- [ ] Unnecessary old sections are removed rather than kept artificially.

---

# 19. Conclusion

Modern SEO is a discipline of engineering, content, and strategy.

The most sustainable principles are:

1. **Make content accessible** to both search engines and users;
2. **Precisely address user intent**;
3. **Provide value that generic pages do not**;
4. **Maintain a consistent technical architecture**;
5. **Build a genuine reputation rather than fabricate signals**;
6. **Measure business impact**, not just rankings;
7. **Adapt strategy to new search interfaces without abandoning fundamentals**.

Therefore, generative AI does not eliminate SEO. On the contrary, it reinforces the importance of technically accessible, reliable, structured, and sufficiently original content to be used as a source. 

---

# 20. Sources and References

## Primary Official References

- Google Search Central — SEO Starter Guide: <https://developers.google.com/search/docs/fundamentals/seo-starter-guide>
- Google Search Essentials: <https://developers.google.com/search/docs/essentials>
- How Google Search Works: <https://developers.google.com/search/docs/fundamentals/how-search-works>
- Helpful, Reliable, and *People-First* Content: <https://developers.google.com/search/docs/fundamentals/creating-helpful-content>
- Crawling and Indexing: <https://developers.google.com/search/docs/crawling-indexing>
- Canonicalization: <https://developers.google.com/search/docs/crawling-indexing/canonicalization>
- Sitemaps: <https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap>
- SEO for JavaScript: <https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics>
- Core Web Vitals: <https://developers.google.com/search/docs/appearance/core-web-vitals>
- Structured Data: <https://developers.google.com/search/docs/appearance/structured-data/sd-policies>
- Spam Policies: <https://developers.google.com/search/docs/essentials/spam-policies>
- AI-Generated Content: <https://developers.google.com/search/docs/fundamentals/using-gen-ai-content>
- AI Features and Websites: <https://developers.google.com/search/docs/appearance/ai-features>
- Optimizing for Generative AI Features: <https://developers.google.com/search/docs/fundamentals/ai-optimization-guide>
- Search Console: <https://search.google.com/search-console/about>
- Schema.org: <https://schema.org/>

## Watchlist

Official search engine documentation should be prioritized for technical rules and policies. Third-party tools are useful for analysis and comparison, but their metrics and estimates do not represent internal search engine metrics.
