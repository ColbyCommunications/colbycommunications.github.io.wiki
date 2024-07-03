## SEO Plugins
SEO plugins in WordPress are add-ons that enhance the functionality of your website by providing tools and features to optimize it for search engines. These plugins help improve your website's visibility in search results, analyze keywords, generate XML sitemaps, optimize meta tags, offer on-page SEO recommendations, integrate with social media, and provide other SEO-related functionalities. They simplify the process of implementing SEO best practices without requiring extensive technical knowledge.

### Yoast SEO & Yoast SEO Premium
[Yoast SEO](https://yoast.com/) is a popular WordPress plugin that helps optimize websites for search engines. It provides a range of tools and features to improve on-page SEO, enhance website visibility, and increase organic traffic. Yoast SEO offers both free and premium versions, with the free version providing a robust set of features for basic SEO needs.

#### Installing Yoast

The preferred method of installing Yoast SEO for Colby subdomains is through Composer and [Wordpress Packagist](https://wpackagist.org/). To add the package, require it in the `composer.json` file as shown:

```
{
    "name": "colbycommunications/news-site",
    "description": "Configuration project for the news.colby.edu site",
    "type": "project",
    "require": {
        "wpackagist-plugin/wordpress-seo": "^19.3",
...
``` 
It should also be set as a "must-use" plugin in the `composer.json` file as shown:

```
...
    "extra": {
        "wordpress-install-dir": "web/wp",
        "installer-paths": {
            "web/wp-content/mu-plugins/{$name}": [
                "type:wordpress-muplugin",
                "wpackagist-plugin/wordpress-seo",
                "wpackagist-plugin/wp-search-with-algolia"
            ],
...
```

#### Configuring Yoast
Yoast configuration guides can be found [here](https://yoast.com/help/configuration-guide-for-yoast-seo/).

## Meta Tags
HTML meta tags are snippets of code placed within the `<head>` section of an HTML document. They provide information about the webpage to search engines and web browsers. While meta tags have evolved over time, their role in SEO remains significant.

Example:
```
<!doctype html>
  <html lang="en-US">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1" />
      <title>Colby Becomes Steward of Two Historic Islands - Colby News</title>
      <meta name="description" content="Colby has become the new steward of Allen Island and Benner Island from the Up East Foundation and 
       the Wyeth Foundation for American Art." />
      <link rel="canonical" href="https://news.colby.edu/story/colby-becomes-steward-of-two-historic-islands/" />
    </head>
...
```

### Meta Title
Title tags, also known as the HTML title element `<title>`, are an essential component of SEO. They define the title of a webpage and appear as the clickable headline in search engine results pages (SERPs) and browser tabs. Title tags play a crucial role in both search engine optimization and user experience.

Example:
```
    <head>
      <title>Colby Becomes Steward of Two Historic Islands - Colby News</title>
    </head>
```

### Meta Description Tag
The meta description tag is an HTML element that provides a brief summary or description of the content on a webpage. Like all other meta tags it is included in the `<head>` section of an HTML document using the `<meta>` tag with the attribute `name="description"`. The meta description tag does not directly impact search engine rankings, but it plays a crucial role in search engine optimization and user engagement.

Example:
```
    <head>
      <meta name="description" content="Colby has become the new steward of Allen Island and Benner Island from the Up East Foundation and 
       the Wyeth Foundation for American Art." />
    </head>
```

the `"content"` attribute specifies the actual content of the meta description. It is where you would provide the brief summary or description of the webpage's content. The content attribute should be filled with a concise and relevant description that accurately reflects the content of the page.


### Meta Robots
The meta robots tag is an HTML element that allows you to communicate specific instructions to search engine crawlers. By using this tag, you can control whether a webpage should be indexed or excluded from search engine results `index` or `noindex`, and whether search engines should follow the links on the page or not `follow` or `nofollow`. These instructions help you manage how search engines interact with your webpage, influencing its visibility and indexing status. It provides a level of control over how search engines understand and handle your content.

Example:
```
    <head>
      <meta name="robots" content="noindex, nofollow"/>
    </head>
```

### Canonical Tag
The canonical tag is an HTML element used to indicate the preferred version of a webpage when duplicate content exists. It helps search engines understand which version should be considered the primary one. By using the canonical tag, you can consolidate ranking signals, prevent penalties for duplicate content, and improve crawl efficiency. It is implemented with the `<link>` tag and the attribute `rel="canonical"`.

Example:
```
    <head>
      <link rel="canonical" href="https://news.colby.edu/story/colby-becomes-steward-of-two-historic-islands/" />
    </head>
```

### Lang Attribute
While not technically a meta tag, the `lang` HTML attribute is an important feature for SEO and Accessibility. It is used to specify the language of the content within an HTML element. It is commonly applied to the `<html>` element to declare the primary language of the webpage, but can be applied to other elements like `<body>`, `<div>`, or any other HTML element that contains text.

The value of the lang attribute follows the language code format defined by the ISO 639-1 or ISO 639-2 standards, representing the language identifier. For example, `"en"` is used for English, `"es"` for Spanish, `"fr"` for French, and so on.

By including the lang attribute in HTML elements, you provide information to search engines, browsers, and assistive technologies about the language used in the content. This helps with language-specific processing, indexing, and accessibility.

Example:
```
  <html lang="en-US">
  </html>
```

## Structured Data
Structured data is JSON data that uses Schema.org rules that allows Google to quickly glean information about a webpage without needing to scrape and interpret the page. Think of it as distilling down all the salient points of a particular web page and delivering it to Google Bot.

Example:

```
<script type="application/ld+json" class="yoast-schema-graph">{
 "@context":"https://schema.org",
 "@graph":[{
  "@type":"WebPage",
  "@id":"https://www.colby.edu/",
  "url":"https://www.colby.edu/",
  "name":"Colby College | Waterville, Maine",
  "isPartOf":{
   "@id":"https://www.colby.edu/#website"},
  "datePublished":"2022-10-19T16:18:32+00:00",
  "dateModified":"2024-06-28T16:39:35+00:00",
  "description":"Colby is a private liberal arts college that offers an undergraduate-focused learning environment with a breadth of programs and unparalleled opportunities for addressing the world’s most complex challenges.",
  "breadcrumb":{
   "@id":"https://www.colby.edu/#breadcrumb"},
  "inLanguage":"en-US",
  "potentialAction":[{
   "@type":"ReadAction",
   "target":["https://www.colby.edu/"]}]},
   {"@type":"BreadcrumbList","@id":"https://www.colby.edu/#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home"}]},{"@type":"WebSite","@id":"https://www.colby.edu/#website","url":"https://www.colby.edu/","name":"Colby College","description":"","potentialAction":[{"@type":"SearchAction","target":{"@type":"EntryPoint","urlTemplate":"https://www.colby.edu/?s={search_term_string}"},"query-input":"required name=search_term_string"}],"inLanguage":"en-US"}]}</script>
```

Using an SEO plugin will automatically generate structured data, however, it may need to be fine-tuned for your particular use case.

Google's developer docs on structured data can be found here: https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data.

## Sitemaps
A sitemap is a file or a webpage that provides a structured list of all the pages and content on a website. It serves as a blueprint, helping both users and search engines navigate and understand the site’s structure. There are two types of sitemaps: XML sitemaps and HTML sitemaps.

### XML Sitemaps
An XML Sitemap is a file that lists the URLs of a website, allowing search engines to crawl and index the site more efficiently. It provides metadata about each URL, such as the last update, change frequency, and importance relative to other URLs on the site. If a site has an XML sitemap, it can usually be accessed with /sitemap.xml in the url.

#### Configuring XML Sitemaps with Yoast
We can leverage Yoast to keep our XML sitemaps up to date in real-time.

The XML sitemap can be enabled in the Yoast plugin settings. You can toggle which content types you want to show in the XML sitemap, such as posts and pages.

### HTML Sitemaps
An HTML Sitemap is a webpage that lists the pages of a website in a structured format, providing a clear overview for users. It helps visitors navigate the site and find content easily.

* HTML sitemaps should be user friendly and easily accessible through the front-end of the site. Usually through a link in the footer.
* The HTML sitemap should include all important pages and should be regularly updated.
* The HTML sitemap should not contain duplicate content.

## Robots.txt
A [robots.txt file](https://developers.google.com/search/docs/crawling-indexing/robots/intro) is a text file placed in the root directory of a website that serves as a set of instructions for search engine crawlers. It tells search engines which pages or sections of the website they are allowed to crawl and index, and which ones should be excluded.

By specifying directives in the robots.txt file, website owners can control how search engines interact with their site. The file can be used to prevent crawling of sensitive or private information, exclude certain pages from search engine indexing, or manage crawl budget by prioritizing important content.

The robots.txt file follows a specific format, with directives such as "User-agent" (identifying the search engine crawler) and "Disallow" (indicating which areas to exclude from crawling). It's important to note that while most search engine crawlers respect the instructions in the robots.txt file, it is not a foolproof security measure and should not be used to hide sensitive information.

Proper configuration and regular checks of the robots.txt file are essential to ensure desired access control and indexing. Incorrectly configured directives can unintentionally block search engines from accessing desired content or fail to prevent access to sensitive information.

### How to Configure a Robots.txt File

## URLS
### Redirects

#### Temporary vs Permanent Redirects
**Temporary Redirects (302):**

Purpose: Used when a URL is temporarily moved to another location. It tells search engines that the change is not permanent and that they should continue to index and rank the original URL.
Usage: Ideal for short-term campaigns, A/B testing, or when content is temporarily unavailable.
SEO Impact: Does not transfer the SEO value (link equity) of the original URL to the new one. Search engines may continue to index the original URL.

**Permanent Redirects (301):**

Purpose: Indicates that a URL has been permanently moved to a new location. It tells search engines to update their index and transfer the ranking power to the new URL.
Usage: Use when permanently moving content, merging duplicate pages, or changing domain names.
SEO Impact: Transfers the SEO value from the old URL to the new one, helping to maintain search engine rankings and link equity.
Best Practices:

**Redirect Strategy**
* Use 301 redirects for permanent changes to ensure SEO benefits are retained.
* Use 302 redirects for temporary changes to prevent loss of SEO value from the original URL.

#### Trailing Slash Mismatch
Trailing slash mismatch occurs when URLs with and without a trailing slash (e.g., /page/ and /page) are treated as separate URLs by search engines.

* Can lead to duplicate content issues if search engines index both versions.
* May split link equity between the two versions, reducing overall page authority.

**Redirect Strategy**
* Use 301 redirects to ensure that all non-preferred versions of URLs redirect to the preferred version. For example, if using urls without a trailing slash, implement 301 redirects from /page/ to /page.
* Ensure all internal links point to the preferred URL format to avoid unnecessary redirects and potential loss of link equity.
* Ensure that the XML sitemap lists URLs in the preferred format only. This aids search engines in indexing the correct versions of your pages.

#### HTTP to HTTPS
Google uses HTTPS as a ranking signal, so secure sites may have a ranking advantage.
Improves user trust and security, potentially increasing click-through rates and engagement.
Mixed content issues (HTTP content on an HTTPS page) can negatively impact user experience and SEO.

**Redirect Strategy:**

Implement 301 redirects from all HTTP URLs to their HTTPS counterparts to ensure the entire site is secure and to consolidate SEO value.

### Crosslinking
Crosslinking involves linking pages within the same website to each other. This helps search engines and users navigate the site.

* Improves site structure and user navigation, enhancing the user experience.
* Helps distribute page authority (link equity) throughout the site.
* Can improve the ranking of pages by associating them with relevant anchor text and context.

**Redirect Strategy:**

When a URL changes, update all crosslinks to use 301 redirects to the new URL to maintain link equity and ensure seamless user navigation.

### Orphaned URLs
Orphaned URLs are pages on a website that are not linked to from any other page on the site.

It is difficult for search engines to discover and index orphaned pages, reducing their visibility in search results.
May lead to poor user experience if valuable content is hidden and not easily accessible.

**Redirect Strategy:**

Identify and use 301 redirects for orphaned URLs to relevant existing pages, integrating their content where appropriate.

### 404s
A 404 error occurs when a requested page is not found on the server. This can happen due to broken links, deleted pages, or incorrect URLs.

* Frequent 404 errors can negatively impact user experience and site crawlability.
* Broken links leading to 404 errors waste crawl budget and may lower the perceived quality of your site by search engines.

**Redirect Strategy**

When managing 404 errors, the primary goal is to redirect users and search engines to relevant content to preserve link equity and improve user experience.

* Redirect to a page with similar or related content. This maintains relevance and helps users find what they are looking for.
* As a last resort, redirect to the homepage. However, this should be avoided if a more relevant page exists.
* Remove internal links that 404
* For external links, use 301 redirects to similar pages or remove them from the site

## HTML Semantic Tags
HTML semantic tags are elements that provide meaning to the content they enclose. These tags describe the role and purpose of the enclosed content, helping both browsers and search engines understand the structure and context of the webpage.

**Purpose:**

* Enhance the readability and accessibility of the content for both users and search engines.
* Improve SEO by providing clear, meaningful structure to the webpage content.
* Facilitate better user experience and accessibility for assistive technologies.

### HTML Semantic Tags for Headings
Headings are used to create a hierarchy of content on a webpage. They range from `<h1>` to `<h6>`, with `<h1>` being the most important and `<h6>` the least.

**Purpose:**
* Provide structure and context to the content.
* Help users and search engines understand the main topics and subtopics on the page.

Headings must be used hierarchically, so that the first heading on the page is an `<h1>` tag, followed by an `<h2>` etc. Using headings out of order will negatively impact accessibility and scores.

### HTML Semantic Tags for Structure
HTML semantic tags for structure define the main sections and layout of a webpage. They help in organizing content in a logical manner.

**Key Tags and Their Uses:**

`<header>`
* Represents introductory content or a set of navigational links.
* Typically contains the site logo, title, and main navigation.

**Example:**
```
<header>
  <h1>Website Title</h1>
  <nav>
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>
</header>
```

`<nav>`
* Represents a section of the page intended for navigation links.
* Usually contains the primary site navigation menu.

**Example:**
```
<nav>
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">Services</a></li>
    <li><a href="#">Portfolio</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>

```

`<main>`
* Denotes the main content of the document. There should be only one <main> element per page.

**Example:**
```
<main>
  <article>
    <h2>Article Title</h2>
    <p>Article content goes here...</p>
  </article>
</main>
```

`<article>`
* Represents a self-contained piece of content that can be independently distributed or reused.
* Suitable for blog posts, news articles, or any independent content.

**Example:**
```
<article>
  <h2>Blog Post Title</h2>
  <p>This is the content of the blog post.</p>
</article>
```

`<section>`
* Groups related content together, typically with a heading.
* Used for thematic grouping of content.

**Example:**
```
<section>
  <h2>Our Services</h2>
  <p>Details about services offered...</p>
</section>
```

`<aside>`
* Represents content that is tangentially related to the main content.
* Often used for sidebars, callout boxes, or advertisements.

**Example:**
```
<aside>
  <h3>Related Articles</h3>
  <ul>
    <li><a href="#">Article 1</a></li>
    <li><a href="#">Article 2</a></li>
  </ul>
</aside>
```

`<footer>`
* Contains footer content such as author information, copyright, links to terms of service, etc.
* Can be used for both page-level and section-level footers.

**Example:**
```
<footer>
  <p>&copy; 2024 Company Name. All rights reserved.</p>
</footer>
```

### HTML Semantic Tags for Text
When writing text with html, the `<p>` tag is used to denote a paragraph. You can use additional semantic HTML tags to provide clarity and emphasis within these paragraphs and other tags to provide cues visually and improve accessibility for screen readers. 

`<strong>`
* Indicates strong importance or emphasis on text, typically rendered in bold.

**Example:**\
`<p>This is <strong>very important</strong> information.</p>`

`<em>`
* Denotes emphasized text, typically rendered in italics.

**Example:**\
`<p>Please <em>read carefully</em> before proceeding.</p>`

`<mark>`
* Highlights text for reference or emphasis, typically rendered with a yellow background.

**Example:**\
`<p>The deadline is <mark>July 15th</mark>.</p>`

`<abbr>`
* Represents an abbreviation or acronym, providing the full description in the `title` attribute.

**Example:**\
`<p>The <abbr title="World Health Organization">WHO</abbr> released new guidelines.</p>`

`<cite>`
* Denotes a reference to a creative work, such as a book, article, or song.

**Example:**\
`<p>The book <cite>The Great Gatsby</cite> was published in 1925.</p>`

`<q>`
* Indicates a short inline quotation, often rendered with quotation marks.

**Example:**\
`<p>She said, <q>I'm excited about the project.</q></p>`

`<blockquote>`
* Represents a longer quotation from another source, usually rendered as an indented block.

**Example:**
```
<blockquote>
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
  <footer>- Author Name</footer>
</blockquote>
```

`<code>`
* Defines a fragment of computer code, typically rendered in a monospace font.

**Example:**\
`<p>To print "Hello, World!" in Python, use <code>print("Hello, World!")</code>.</p>`

## Google Search Console
GSC is Google's tool for analyzing and managing your site's search results, performance, and site maps. Every Colby site that goes live needs to be added to GSC with sitemap added. This will notify Google that we want this site crawled and indexed. It takes a few weeks for results to show on Google.

Colby's GSC account is [here](https://search.google.com/search-console?resource_id=sc-domain%3Acolby.edu).

## Google Publisher Center
GPC is how a site is registered as a Google News site. 

Colby's account is [here](https://publishercenter.google.com/?publication=CAowh_L7Cg).

## Bing Webmaster Tools
Like Google Search Console, Bing Webmaster Tools is Microsoft's tool for analyzing and managing your site's Bing search results.

Colby's account is [here](https://www.bing.com/webmasters?tid=72794acc-5d7e-4363-97ee-c57a71692fe6)
### News PubHub