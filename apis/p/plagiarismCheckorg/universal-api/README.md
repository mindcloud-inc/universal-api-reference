# <img src="https://images.mindcloud.co/apps/icons/plagiarism-checkorg_1775064839589.png" alt="PlagiarismCheck.org logo" width="28" height="28"> PlagiarismCheck.org: Universal API

Check plagiarism, detect AI content, and retrieve detailed reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/plagiarismCheckorg/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://plagiarismcheck.org
- **Vendor API docs:** https://plagiarismcheck.org/for-developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Plagiarism Text Before Submit](actions/validate-plagiarism-text-before-submit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plagiarismCheckorg/actions/validate-plagiarism-text-before-submit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

## Actions (15)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Organization Check](actions/delete-organization-check.md) | delete |  |
| [Get AI Check Report](actions/get-ai-check-report.md) | read |  |
| [Get AI Check Status](actions/get-ai-check-status.md) | read |  |
| [Get Organization Check Status](actions/get-organization-check-status.md) | read |  |
| [Get Organization Report](actions/get-organization-report.md) | read |  |
| [Get Plagiarism Check Status](actions/get-plagiarism-check-status.md) | read |  |
| [Get Plagiarism Report](actions/get-plagiarism-report.md) | read |  |
| [Submit AI Check For B2B Group](actions/submit-ai-check-for-b2b-group.md) | create |  |
| [Submit AI Check From File](actions/submit-ai-check-from-file.md) | create |  |
| [Submit AI Check From Text](actions/submit-ai-check-from-text.md) | create |  |
| [Submit Organization Check With Custom Author](actions/submit-organization-check-with-custom-author.md) | create |  |
| [Submit Organization File Check](actions/submit-organization-file-check.md) | create |  |
| [Submit Organization Plagiarism Check](actions/submit-organization-plagiarism-check.md) | create |  |
| [Submit Plagiarism Check](actions/submit-plagiarism-check.md) | create |  |
| [Validate Plagiarism Text Before Submit](actions/validate-plagiarism-text-before-submit.md) | read |  |

