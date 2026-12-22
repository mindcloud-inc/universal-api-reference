# <img src="https://images.mindcloud.co/apps/icons/review-stream_1775054452533.png" alt="ReviewStream logo" width="28" height="28"> ReviewStream: Universal API

Collect customer reviews, manage surveys, and run feedback campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reviewStream/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reviewstream.ai/
- **Vendor API docs:** https://support.reviewstream.ai/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Reviews](actions/list-reviews.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviewStream/actions/list-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from ReviewStream. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from ReviewStream. |

