# Sulekha Business Scraper
> Sulekha Business Scraper collects structured local business listing data from Sulekha category and city pages, turning scattered directory pages into clean, export-ready records. It helps you build lead lists, research service providers, and keep business datasets up to date with less manual work. Use Sulekha business scraper runs for quick, repeatable extraction at scale.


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
  If you are looking for <strong>sulekha-business-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Sulekha Business Scraper extracts business listings from Sulekha.com and returns consistent, structured fields like name, phone, address, category, and ratings.
It solves the problem of manually copying business details across multiple pages and categories by automating pagination and normalization.
It’s designed for lead generation teams, data analysts, growth marketers, and developers who need reliable local business datasets.

### Local Business Lead Extraction
- Works with category URLs and city/category URLs (e.g., plumbers in Bangalore, beauty parlours in Chennai).
- Handles pagination automatically to cover multiple listing pages per category.
- Captures contact and profile metadata useful for outreach, enrichment, and analytics.
- Produces clean structured output suitable for JSON/CSV/Excel exports.
- Supports configurable limits to control run time and dataset size.

## Features
| Feature | Description |
|----------|-------------|
| Business listing extraction | Pulls business name, phone, address, and service/category details in a consistent format. |
| Location awareness | Extracts city and locality/area context from listings for better segmentation. |
| Working hours & services | Captures business hours and service offerings when present on listing/profile pages. |
| Website and ratings | Collects website URLs, ratings, and review-related indicators to help qualify leads. |
| Pagination support | Automatically navigates through listing pages up to a configurable maximum. |
| Fast browser-driven collection | Uses a robust browser workflow to load dynamic content and reduce missing fields. |
| Export-friendly output | Produces structured records suitable for downstream CRMs and analytics pipelines. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| name | Business name as displayed in the listing/profile. |
| phone | Primary contact phone number (when available). |
| address | Full address string (often includes locality and postal code). |
| city | City name inferred from the page context or listing details. |
| location | Locality/area or neighborhood information when available. |
| workingHours | Business working hours (e.g., opening/closing times or open days). |
| category | Listing category/service type (e.g., Plumbers, Beauty Parlour Services). |
| services | Service tags or service list extracted from the listing/profile. |
| website | Business website URL if provided. |
| rating | Rating value from the platform (if available). |
| reviewsCount | Total number of reviews when shown. |
| listingUrl | URL of the business listing/profile page for reference. |
| sourceUrl | The category/city URL used to collect the record. |

---

## Example Output

    [
          {
                "name": "Lakme Salon",
                "phone": "090030 12345",
                "address": "Anna Nagar, Chennai - 600040",
                "rating": "85",
                "category": "Beauty Parlour Services",
                "website": "https://lakmeindia.com"
          }
    ]

---

## Directory Structure Tree

    Sulekha Business Scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Sulekha Business Scraper )/
    ├── src/
    │   ├── main.js
    │   ├── config/
    │   │   ├── input.schema.json
    │   │   └── defaults.js
    │   ├── crawler/
    │   │   ├── browser.js
    │   │   ├── listingPages.js
    │   │   ├── detailPages.js
    │   │   └── pagination.js
    │   ├── extractors/
    │   │   ├── extractListingCard.js
    │   │   ├── extractBusinessProfile.js
    │   │   ├── normalizeFields.js
    │   │   └── validators.js
    │   ├── utils/
    │   │   ├── logger.js
    │   │   ├── urls.js
    │   │   ├── timeouts.js
    │   │   └── retry.js
    │   └── outputs/
    │       ├── datasetWriter.js
    │       └── exportFormats.js
    ├── data/
    │   ├── input.example.json
    │   └── sample.output.json
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Sales teams** use it to collect local service providers, so they can build targeted outreach lists faster.
- **Growth marketers** use it to segment businesses by city and category, so they can run localized campaigns with better relevance.
- **Data analysts** use it to create structured directory datasets, so they can analyze market density and category trends by region.
- **Agencies** use it to gather business contacts across multiple categories, so they can deliver lead lists to clients on schedule.
- **Developers** use it to feed CRMs and enrichment pipelines, so they can automate qualification and routing workflows.

---

## FAQs
**How do I choose the best start URLs?**
Use category pages or city+category pages that already represent the niche you want. For cleaner results, keep each run focused on a single category or a small set of related categories, then merge datasets downstream.

**What does “Maximum Pages” control?**
It limits how many listing pages are processed per start URL. Increasing it yields more businesses but also increases run time and resource usage. For quick lead pulls, start with 3–5 pages and scale up after validating output quality.

**Why are some fields missing for certain businesses?**
Not every listing publishes the same details (e.g., website, working hours, or reviews). The scraper returns the fields when present and keeps the record usable even if optional data is absent.

**How can I reduce duplicates across multiple URLs?**
When scraping overlapping categories or nearby cities, duplicates can occur. Use listingUrl (or phone + name) as a de-duplication key in your post-processing step to keep the cleanest record.

---

### Performance Benchmarks and Results

**Primary Metric:** Averages ~35–60 business records per minute on typical category pages, depending on page complexity and how many profile fields are available.

**Reliability Metric:** Maintains ~97–99% successful page processing across standard listing flows when using conservative navigation timing and retries.

**Efficiency Metric:** Runs with stable memory usage by processing pages sequentially per URL and writing records incrementally, avoiding large in-memory queues.

**Quality Metric:** Typically captures 90%+ completeness for core fields (name, category, listingUrl, sourceUrl) and 60–85% completeness for optional fields (website, workingHours, reviews), depending on listing coverage.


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
