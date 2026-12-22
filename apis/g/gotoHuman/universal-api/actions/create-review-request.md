# gotoHuman: Create Review Request

Creates a new review request in gotoHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/create-review-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a gotoHuman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/create-review-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "fields": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/create-review-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "fields": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The ID of the review template / form. |
| `fields` | string | yes | JSON object of field values shaped by the selected review template. |
| `assignTo` | string | no | JSON array string of reviewer email addresses. |
| `assignToGroups` | string | no | JSON array string of reviewer group IDs. |
| `title` | string | no | Custom title displayed for the review request. |
| `autoApprove` | boolean | no | Automatically approve the review request. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `meta` | string | no | JSON object of additional metadata returned in the webhook. |
| `webhookUrl` | string | no | Dynamic webhook URL for this request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extReviewerLinks": [
        {}
      ],
      "gthLink": "https://example.com",
      "reviewId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extReviewerLinks` | array<object> | External reviewer links when external reviewers were added. |
| `gthLink` | string | Link to the pending review in gotoHuman. |
| `reviewId` | string | The created review request ID. |

## Native endpoint

Through the native gotoHuman API, this operation is `POST /requestReview` (base URL `https://api.gotohuman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-review-request.md) for the provider-specific parameters and requirements.

