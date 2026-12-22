# <img src="https://images.mindcloud.co/apps/icons/sharp-api_1776270170382.png" alt="SharpAPI logo" width="28" height="28"> SharpAPI: Universal API

Generate, analyze, and extract structured content and utility data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sharpAPI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sharpapi.com
- **Vendor API docs:** https://documenter.getpostman.com/view/31106842/2s9Ye8faUp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Skills List](actions/retrieve-skills-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/retrieve-skills-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Address Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Addresses](actions/detect-addresses.md) | create | Creates an address detection job in SharpAPI. |

### Ai Content Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Ai Generated Content](actions/detect-ai-generated-content.md) | create | Creates an AI content detection job in SharpAPI. |

### Airport

| Action | Operation | Description |
| --- | --- | --- |
| [Get Airport By Iata Code](actions/get-airport-by-iata-code.md) | read | Retrieves an airport by IATA code from SharpAPI. |
| [Get Airport By Id](actions/get-airport-by-id.md) | read | Retrieves an airport from SharpAPI. |
| [List Airports](actions/list-airports.md) | read | Retrieves airports from SharpAPI. |

### Custom Thank You Email Job

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Custom Thank You Email](actions/generate-custom-thank-you-email.md) | create | Creates a thank you email job in SharpAPI. |

### Email Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Emails](actions/detect-emails.md) | create | Creates an email detection job in SharpAPI. |

### Flight Duration

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Flight Duration](actions/calculate-flight-duration.md) | read | Retrieves flight duration details from SharpAPI. |

### Hospitality Product Categorization Job

| Action | Operation | Description |
| --- | --- | --- |
| [Categorize Hospitality Product](actions/categorize-hospitality-product.md) | create | Creates a hospitality product categorization job in SharpAPI. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Invoice](actions/parse-invoice.md) | create | Creates an invoice parsing job in SharpAPI. |

### Job Description

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Job Description](actions/generate-job-description.md) | create | Creates a job description in SharpAPI. |

### Job Position

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Positions](actions/list-job-positions.md) | read | Retrieves job positions from SharpAPI. |

### Keywords Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Keywords Tags](actions/generate-keywords-tags.md) | create | Creates keywords and tags in SharpAPI. |

### Paraphrased Text

| Action | Operation | Description |
| --- | --- | --- |
| [Paraphrase Text](actions/paraphrase-text.md) | create | Creates a text paraphrase job in SharpAPI. |

### Phone Number Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Phone Numbers](actions/detect-phone-numbers.md) | create | Creates a phone number detection job in SharpAPI. |

### Product Categorization Job

| Action | Operation | Description |
| --- | --- | --- |
| [Categorize Product](actions/categorize-product.md) | create | Creates a product categorization job in SharpAPI. |

### Product Description Job

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Product Description](actions/generate-product-description.md) | create | Creates a product description job in SharpAPI. |

### Product Intro Job

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Product Intro](actions/generate-product-intro.md) | create | Creates a product intro job in SharpAPI. |

### Product Review Sentiment Job

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Product Review Sentiment](actions/analyze-product-review-sentiment.md) | create | Creates a product review sentiment job in SharpAPI. |

### Profanity Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Profanity](actions/detect-profanity.md) | create | Creates a profanity detection job in SharpAPI. |

### Proofread Text

| Action | Operation | Description |
| --- | --- | --- |
| [Proofread Text](actions/proofread-text.md) | create | Creates a proofreading job in SharpAPI. |

### Related Job Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Related Job Positions](actions/generate-related-job-positions.md) | create | Creates related job positions in SharpAPI. |

### Related Skills

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Related Skills](actions/generate-related-skills.md) | create | Creates a related skills job in SharpAPI. |

### Resume Cv

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Resume CV](actions/parse-resume-cv.md) | create | Creates a resume parsing job in SharpAPI. |

### Resume Cv Job Match Score

| Action | Operation | Description |
| --- | --- | --- |
| [Score Resume CV Job Match](actions/score-resume-cv-job-match.md) | create | Creates a resume job match scoring job in SharpAPI. |

### Scraped Url Content

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape URL Content](actions/scrape-url-content.md) | create | Scrapes content from a URL with SharpAPI. |

### Seo Social Media Tags Job

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Seo Social Media Tags](actions/generate-seo-social-media-tags.md) | create | Creates SEO and social media tags in SharpAPI. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Skills List](actions/retrieve-skills-list.md) | read | Retrieves skills from SharpAPI. |

### Spam Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Spam](actions/detect-spam.md) | create | Creates a spam detection job in SharpAPI. |

### Text Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Text](actions/summarize-text.md) | create | Creates a text summary job in SharpAPI. |

### Tours Activities Product Categorization Job

| Action | Operation | Description |
| --- | --- | --- |
| [Categorize Tours Activities Product](actions/categorize-tours-activities-product.md) | create | Creates a tours activities categorization job in SharpAPI. |

### Translated Text

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | create | Creates a text translation job in SharpAPI. |

### Travel Review Sentiment Job

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Travel Review Sentiment](actions/analyze-travel-review-sentiment.md) | create | Creates a travel review sentiment job in SharpAPI. |

### Url Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Urls](actions/detect-urls.md) | create | Creates a URL detection job in SharpAPI. |

