## SEO Plugins
### Yoast SEO & Yoast SEO Premium
Yoast SEO is a popular WordPress plugin that helps optimize websites for search engines. It provides a range of tools and features to improve on-page SEO, enhance website visibility, and increase organic traffic. Yoast SEO offers both free and premium versions, with the free version providing a robust set of features for basic SEO needs.

#### How to Configure Yoast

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
```

### Title Tags
Title tags, also known as the HTML title element `<title>`, are an essential component of SEO. They define the title of a webpage and appear as the clickable headline in search engine results pages (SERPs) and browser tabs. Title tags play a crucial role in both search engine optimization and user experience.

Example:
```
    <head>
      <title>Colby Becomes Steward of Two Historic Islands - Colby News</title>
    </head>
```

### Meta Description Tags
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

### Adding Meta Tags with Yoast

## Sitemaps
### XML Sitemaps
### HTML Sitemaps

## Robots.txt
### What is a Robots.txt File?
### How to Configure a Robots.txt File

## Redirects
### Temporary vs Permanent Redirects

## Google Search Console

## Google Publisher Center

## Bing News PubHub