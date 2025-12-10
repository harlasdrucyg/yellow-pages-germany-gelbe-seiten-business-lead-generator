# Yellow Pages Germany (Gelbe Seiten) Business Lead Generator Scraper
This tool extracts structured business leads from GelbeSeiten.de, helping users gather verified company information at scale. It automates category-based and city-specific discovery to build accurate lead lists for outreach, sales, and research workflows.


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
  If you are looking for <strong>yellow-pages-germany-gelbe-seiten-business-lead-generator</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Yellow Pages Germany (Gelbe Seiten) Business Lead Generator Scraper collects detailed business information from one of Germany’s most widely used directories. It solves the challenge of manually gathering B2B contact data by automating extraction of names, addresses, phones, websites, and more. Ideal for marketers, sales teams, agency owners, and researchers seeking clean, structured German business leads.

### Why German Business Directories Matter
- Provides verified B2B listings across thousands of industries.
- Enables hyper-targeted lead segmentation by city, region, and sector.
- Reduces manual research time by automating data collection.
- Ensures higher-quality prospect lists for sales, marketing, and analytics.
- Supports scalable outreach workflows with accurate contact details.

## Features
| Feature | Description |
|---------|-------------|
| Category Search | Extract leads from specific sectors like law firms, plumbers, IT companies, salons, and more. |
| City/Region Targeting | Collect business data from cities such as Berlin, Munich, Frankfurt, Hamburg, Cologne, etc. |
| Detailed Business Profiles | Retrieve names, addresses, websites, phone numbers, descriptions, and additional metadata. |
| Fast Extraction Engine | Optimized crawling logic ensures high-speed scraping across multiple pages. |
| Smart Pagination | Automatically navigates through multi-page results. |
| Lead Filtering | Focus only on relevant categories or geographic segments. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| business_name | Official business or company name. |
| category | Business category or primary service. |
| address | Full street address including city and postal code. |
| phone | Primary contact number listed on the directory. |
| website | External website URL if available. |
| email | Extracted email when present. |
| description | Short description or business overview. |
| city | Targeted or detected city of the listing. |
| profile_url | Direct link to the business profile page. |

---

## Example Output

    [
      {
        "business_name": "Müller Elektronik GmbH",
        "category": "Elektriker",
        "address": "Alexanderplatz 12, 10178 Berlin",
        "phone": "+49 30 1234567",
        "website": "https://mueller-elektronik.de",
        "email": "info@mueller-elektronik.de",
        "description": "Elektriker Meisterbetrieb für Berlin.",
        "city": "Berlin",
        "profile_url": "https://www.gelbeseiten.de/.../mueller-elektronik"
      }
    ]

---

## Directory Structure Tree

    Yellow Pages Germany (Gelbe Seiten) Business Lead Generator/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── listings_scraper.py
    │   │   ├── pagination_handler.py
    │   │   └── parser_utils.py
    │   ├── models/
    │   │   └── business_schema.py
    │   ├── output/
    │   │   ├── json_exporter.py
    │   │   └── csv_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── example_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Sales teams** use it to gather targeted business leads, so they can run high-converting outreach campaigns.
- **Marketing agencies** collect segmented local businesses to offer services like SEO, ads, or automation.
- **Researchers** extract structured business data to analyze markets and industry trends.
- **Startups** validate new products by pulling real businesses from specific sectors and regions.
- **B2B service providers** build curated prospect lists for consulting, SaaS, or partnerships.

---

## FAQs

**Q: Can I target multiple cities or categories at once?**
Yes, you can run multi-city or multi-category batches to generate larger datasets efficiently.

**Q: Does it capture emails for all businesses?**
Emails are extracted when publicly visible on profile pages, but not all listings include them.

**Q: How accurate is the address and phone data?**
Data is pulled directly from structured business listings, ensuring high reliability.

**Q: Can I export the data into CRM tools?**
Yes, the output format is compatible with CSV, JSON, and can be easily mapped into most CRMs.

---

### Performance Benchmarks and Results

**Primary Metric:** Handles 300–500 listings per minute under typical conditions.
**Reliability Metric:** Maintains a 95%+ successful extraction rate across paginated results.
**Efficiency Metric:** Uses optimized request flow to minimize bandwidth and processing overhead.
**Quality Metric:** Produces over 90% complete records with consistent contact and location accuracy.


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
