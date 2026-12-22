# <img src="https://images.mindcloud.co/apps/icons/diabolocom-logo_1776944390959.jpeg" alt="Diabolocom logo" width="28" height="28"> Diabolocom: Universal API

Diabolocom AI APIs for submitting text and audio analysis jobs and retrieving asynchronous job results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/diabolocom/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.diabolocom.com/
- **Vendor API docs:** https://developer.diabolocom.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Job Status](actions/get-job-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diabolocom/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "job_123",
    "expires": "string",
    "signature": "string"
  }
}'
```

## Actions (15)

### Contact Reason Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Contact Reason](actions/detect-contact-reason.md) | create | Creates a contact reason detection job in Diabolocom. |

### Email Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Email Addresses](actions/extract-email-addresses.md) | create | Creates an email address extraction job in Diabolocom. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves a task job status from Diabolocom. |

### Language Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Languages Used](actions/detect-languages-used.md) | create | Creates a language detection job in Diabolocom. |

### Location Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Locations](actions/extract-locations.md) | create | Creates a location extraction job in Diabolocom. |

### Mail Tag Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Mail Tags](actions/extract-mail-tags.md) | create | Creates a mail tag extraction job in Diabolocom. |

### Monetary Value Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Monetary Values](actions/extract-monetary-values.md) | create | Creates a monetary value extraction job in Diabolocom. |

### Person Name Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Person Names](actions/extract-person-names.md) | create | Creates a person name extraction job in Diabolocom. |

### Phone Number Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Phone Numbers](actions/extract-phone-numbers.md) | create | Creates a phone number extraction job in Diabolocom. |

### Product Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Products](actions/extract-products.md) | create | Creates a product extraction job in Diabolocom. |

### Question Answering Job

| Action | Operation | Description |
| --- | --- | --- |
| [Answer Question](actions/answer-question.md) | create | Creates a question answering job in Diabolocom. |

### Rating Estimation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Rating](actions/estimate-rating.md) | create | Creates a rating estimation job in Diabolocom. |

### Satisfaction Factors Job

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Satisfaction Factors](actions/detect-satisfaction-factors.md) | create | Creates a satisfaction factor detection job in Diabolocom. |

### Touchpoint Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Touchpoints](actions/extract-touchpoints.md) | create | Creates a touchpoint extraction job in Diabolocom. |

### Translation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | create | Creates a text translation job in Diabolocom. |

