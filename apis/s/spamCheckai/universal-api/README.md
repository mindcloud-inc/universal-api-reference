# <img src="https://images.mindcloud.co/apps/icons/spam-checkai_1774463215180.png" alt="SpamCheck.ai logo" width="28" height="28"> SpamCheck.ai: Universal API

SpamCheck.ai provides API-driven spam detection, email/IP validation, profanity checks, risky URL checks, language detection, and lead scoring for user-generated submissions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spamCheckai/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spamcheck.ai
- **Vendor API docs:** https://app.spamcheck.ai/api_docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spam Reports](actions/list-spam-reports.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spamCheckai/actions/list-spam-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Check Submission for Spam](actions/check-submission-for-spam.md) | read | Checks a submission for spam in SpamCheck.ai. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Spam Report](actions/create-spam-report.md) | create | Creates a new spam report in SpamCheck.ai. |
| [Delete Spam Report](actions/delete-spam-report.md) | delete | Deletes a spam report from SpamCheck.ai. |
| [List Spam Reports](actions/list-spam-reports.md) | read | Retrieves saved spam reports from SpamCheck.ai. |

