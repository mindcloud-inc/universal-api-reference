# <img src="https://images.mindcloud.co/apps/icons/encodian_1777477355150.jpeg" alt="Encodian - General logo" width="28" height="28"> Encodian - General: Universal API

Encodian Flowr General provides Power Automate-compatible actions for AI document processing, translation, archive creation and extraction, email processing, file search/replace, and subscription status checks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianGeneral/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr/
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/encodiangeneral/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Subscription Flowr And Vertr Status](actions/subscription-flowr-and-vertr-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/subscription-flowr-and-vertr-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Email Extract Attachments](actions/email-extract-attachments.md) | read | Extracts attachments from an email file in Encodian. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [AI Process Bank Check US](actions/ai-process-bank-check-us.md) | read | Extracts US bank check data with Encodian AI. |
| [AI Process Bank Statement US](actions/ai-process-bank-statement-us.md) | read | Extracts US bank statement data with Encodian AI. |
| [AI Process Contract](actions/ai-process-contract.md) | read | Extracts contract data from a file with Encodian AI. |
| [AI Process Credit Card](actions/ai-process-credit-card.md) | read | Extracts credit card data from images with Encodian AI. |
| [AI Process Health Insurance Card US](actions/ai-process-health-insurance-card-us.md) | read | Extracts US health insurance card data with Encodian AI. |
| [AI Process ID Document](actions/ai-process-id-document.md) | read | Extracts ID document data from a file with Encodian AI. |
| [AI Process Invoice](actions/ai-process-invoice.md) | read | Extracts invoice data from a file with Encodian AI. |
| [AI Process Mortgage Document US](actions/ai-process-mortgage-document-us.md) | read | Extracts US mortgage document data with Encodian AI. |
| [AI Process Pay Stub US](actions/ai-process-pay-stub-us.md) | read | Extracts US pay stub data with Encodian AI. |
| [AI Process Receipt](actions/ai-process-receipt.md) | read | Extracts receipt data from a file with Encodian AI. |
| [AI Process Tax Document US](actions/ai-process-tax-document-us.md) | read | Extracts US tax document data with Encodian AI. |
| [AI Speech To Text](actions/ai-speech-to-text.md) | read | Transcribes speech from an audio file in Encodian. |
| [AI Translate File](actions/ai-translate-file.md) | create | Translates a file to a target language with Encodian AI. |
| [File Replace Text With Image](actions/file-replace-text-with-image.md) | update | Replaces text placeholders with images in a file. |
| [File Search And Replace Text](actions/file-search-and-replace-text.md) | update | Searches and replaces text in a file. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Email Extract Metadata](actions/email-extract-metadata.md) | read | Extracts metadata from an email file in Encodian. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Create ZIP](actions/archive-create-zip.md) | create | Creates a ZIP archive from files in Encodian. |
| [Archive Extract](actions/archive-extract.md) | read | Extracts files from a ZIP archive in Encodian. |
| [Archive Extract V2](actions/archive-extract-v2.md) | read | Extracts files from a ZIP archive with Encodian V2. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [AI Run Prompt Text](actions/ai-run-prompt-text.md) | create | Runs a custom AI text prompt in Encodian. |
| [AI Translate Text Multiple](actions/ai-translate-text-multiple.md) | create | Translates multiple text strings with Encodian AI. |
| [AI Translate Text Single](actions/ai-translate-text-single.md) | create | Translates a text block with Encodian AI. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Subscription Flowr And Vertr Status](actions/subscription-flowr-and-vertr-status.md) | read | Retrieves Flowr and Vertr subscription status from Encodian. |

