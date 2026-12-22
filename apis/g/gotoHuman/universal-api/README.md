# <img src="https://images.mindcloud.co/apps/icons/goto-human_1775824565268.png" alt="gotoHuman logo" width="28" height="28"> gotoHuman: Universal API

Request, review, and manage human approvals for AI workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gotoHuman/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.gotohuman.com
- **Vendor API docs:** https://docs.gotohuman.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Review Forms](actions/list-review-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Files](actions/upload-files.md) | create | Uploads files to gotoHuman. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review Request](actions/create-review-request.md) | create | Creates a new review request in gotoHuman. |
| [Fetch Responses](actions/fetch-responses.md) | read | Retrieves past review responses from gotoHuman. |
| [Query Responses](actions/query-responses.md) | read |  |
| [Update Review Request](actions/update-review-request.md) | update | Updates an existing review request in gotoHuman. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Schema](actions/get-form-schema.md) | read | Retrieves a review form schema from gotoHuman. |
| [List Review Forms](actions/list-review-forms.md) | read | Retrieves review templates from gotoHuman. |

