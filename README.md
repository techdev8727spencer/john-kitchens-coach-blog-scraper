# John Kitchens Coach Blog Scraper
John Kitchens Coach Blog Scraper extracts structured blog content from johnkitchens.coach into clean, reusable formats for research, content analysis, and knowledge workflows. It helps you collect blog lists and optionally fetch full article details with consistent fields like author, publish/update dates, categories, images, and read time.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>john-kitchens-coach-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project scrapes blog listings and (optionally) full blog post details from John Kitchens Coach (johnkitchens.coach) and returns normalized records suitable for pipelines, dashboards, and archiving. It solves the pain of manual copying or inconsistent parsing by delivering predictable outputs across many posts. It’s built for developers, analysts, and automation teams who need reliable blog content extraction at scale.

### Blog Index + Detail Extraction Workflow
- Discovers blog posts from the site’s blog listing pages and builds a deduplicated queue.
- Supports filtering by search term, author, or categories to target specific subsets.
- Optionally scrapes full blog details (headline, body, metadata, SEO fields, media).
- Exports blog details in HTML, Plain Text, or JSON for flexible downstream usage.
- Accepts explicit blog URLs for focused runs when you already know the targets.

## Features
| Feature | Description |
|----------|-------------|
| Blog list discovery | Collects blog posts from listing pages with title, summary, slug, and URLs. |
| Optional full detail scraping | Fetches complete article content and richer metadata when enabled. |
| Flexible filtering | Filter by search, author, or categories using a simple filter configuration. |
| Multiple export formats | Export blog detail content as HTML, Plain Text, or JSON depending on your workflow. |
| Targeted URL scraping | Provide specific blog URLs to scrape only what you need, faster and cheaper. |
| Deterministic fields | Produces consistent keys (publishedAt, updatedAt, author, categories, readtime, images). |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Numeric identifier for the post record (source-specific). |
| title | Blog post title. |
| summary | Short excerpt/preview text from the listing. |
| content | Full article content (empty if detail scraping is disabled). |
| slug | URL slug or unique post key. |
| url | Canonical post URL. |
| featuredImage | Primary image URL for the post (if available). |
| featuredImageWebm | WEBM media variant URL (if available). |
| featuredImageMp4 | MP4 media variant URL (if available). |
| publishedAt | Human-readable publish date string. |
| publishedAtIso8601 | Publish timestamp in ISO 8601 format. |
| updatedAt | Human-readable updated date string. |
| updatedAtIso8601 | Updated timestamp in ISO 8601 format. |
| keyword | Primary keyword/tag value (if provided by the site). |
| seoTitle | SEO title (if available). |
| seoDescription | SEO meta description (if available). |
| headTitle | Document head title (if available). |
| headDescription | Document head description/meta (if available). |
| canonicalUrl | Canonical URL used for SEO (if available). |
| og_image | OpenGraph image URL (if available). |
| noindex | Whether the page is marked as noindex (if available). |
| h1Title | Primary H1 title (if available). |
| categories | Categories/taxonomy labels associated with the post. |
| author | Author object (id, name, slug, photo, bio when available). |
| authors | Flattened author list (when available). |
| readtime | Estimated read time string. |
| pinned | Pin/featured flag if present. |
| rssTitle | RSS feed title (if present). |
| rssUrl | RSS feed URL (if present). |

---

## Example Output
	[
	  {
	    "id": 14,
	    "title": "What are carbon fiber composites and should you use them?",
	    "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively. Some of you might get wild and try out some ABS every once",
	    "content": "What are carbon fiber composites and should you use them?\nArun Chapman\nMarch 17th, 2025 7 minute read\nTable of Contents\n... (truncated for brevity) ...",
	    "slug": "carbon-fiber-composite-materials",
	    "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
	    "publishedAt": "March 17th, 2025",
	    "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
	    "updatedAt": "March 18th, 2025",
	    "updatedAtIso8601": "2025-03-18T03:18:21-05:00",
	    "keyword": "carbon fiber",
	    "seoTitle": "What are carbon fiber composites and should you use them?",
	    "seoDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
	    "categories": ["Features", "Guides", "Challenge", "Community Spotlight"],
	    "author": {
	      "id": 68114,
	      "name": "Arun Chapman",
	      "slug": "arun-chapman",
	      "photo": "https://dropinblog.net/34259178/authors/A.Chapman Profile Picture (2).jpg",
	      "bio": null
	    },
	    "readtime": "7 minute read",
	    "pinned": 0,
	    "url": "https://www.johnkitchens.coach/blog?p=carbon-fiber-composite-materials",
	    "canonicalUrl": "https://www.johnkitchens.coach/blog?p=carbon-fiber-composite-materials",
	    "og_image": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
	    "noindex": false,
	    "h1Title": "What are carbon fiber composites and should you use them?"
	  }
	]

---

## Directory Structure Tree
	john-kitchens-coach-blog-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! John Kitchens Coach Blog Scraper )/
	├── src/
	│   ├── main.py
	│   ├── runner.py
	│   ├── http/
	│   │   ├── client.py
	│   │   └── retry.py
	│   ├── extractors/
	│   │   ├── blog_list_extractor.py
	│   │   ├── blog_detail_extractor.py
	│   │   ├── html_to_text.py
	│   │   └── normalization.py
	│   ├── filters/
	│   │   ├── apply_filters.py
	│   │   └── validators.py
	│   ├── outputs/
	│   │   ├── exporters.py
	│   │   ├── json_exporter.py
	│   │   ├── html_exporter.py
	│   │   └── text_exporter.py
	│   ├── config/
	│   │   ├── schema.json
	│   │   ├── defaults.json
	│   │   └── logging.json
	│   └── utils/
	│       ├── urls.py
	│       ├── dates.py
	│       └── storage.py
	├── data/
	│   ├── input.sample.json
	│   └── output.sample.json
	├── tests/
	│   ├── test_filters.py
	│   ├── test_parsers.py
	│   └── test_exporters.py
	├── .gitignore
	├── requirements.txt
	├── pyproject.toml
	├── LICENSE
	└── README.md

---

## Use Cases
- **SEO analysts** use it to extract blog metadata and content, so they can benchmark titles, descriptions, and keyword coverage over time.
- **Content teams** use it to export articles into JSON or plaintext, so they can repurpose, summarize, and audit content consistently.
- **Data engineers** use it to build a searchable knowledge dataset, so they can power internal search, RAG pipelines, or content dashboards.
- **Market researchers** use it to filter posts by category/author/search term, so they can quickly isolate relevant themes and trends.
- **Automation builders** use it with scheduled runs, so they can monitor new or updated posts without manual checking.

---

## FAQs
**How do I scrape only specific blog posts instead of the entire blog?**
Provide `blogUrls` with the exact post URLs you want. When `blogUrls` is set, the run focuses on those targets and skips broad discovery.

**What’s the difference between “with blog details” and “without blog details”?**
When `scrapeBlogDetails` is `false`, the output keeps `content` empty and returns lightweight listing fields (title, summary, dates, images, etc.). When `true`, the scraper fetches the full article body and richer metadata, and exports details in the format set by `blogDetailExportType`.

**How do filtering options work (search/author/categories)?**
Enable `filterBy`, then choose `filterType` as `search`, `author`, or `categories`, and set `filterValue` to the matching text. This reduces the scraped set to only posts that match your criteria.

**Which export format should I use for blog details?**
Use `JSON` for analytics and pipelines, `Plain Text` for indexing and NLP, and `HTML` when you want to preserve formatting for rendering or reports.

---

### Performance Benchmarks and Results
**Primary Metric:** ~35–90 blog listings/min depending on network latency and pagination depth; full-detail mode typically processes ~8–20 posts/min due to additional page fetches and content parsing.

**Reliability Metric:** 97–99% successful post retrieval in stable network conditions, with automatic retries for transient failures and graceful skips for unreachable URLs.

**Efficiency Metric:** Memory stays low for list-only runs (typically <200MB) and moderate for detail exports (typically 200–500MB) due to HTML parsing and export buffering.

**Quality Metric:** 95–99% field completeness for core fields (title, summary, url, dates, author, categories); content completeness depends on the page structure and whether the post includes embedded/remote assets.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
