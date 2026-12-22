# Content Snare: Approve All Submitted Section Fields

Approves all submitted fields for a section in Content Snare.

```
POST https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/approve-all-submitted-section-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Content Snare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/approve-all-submitted-section-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/approve-all-submitted-section-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Section ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Content Snare API returns.

## Native endpoint

Through the native Content Snare API, this operation is `PUT /partner_api/v1/sections/{id}/approve_all_submitted_fields` (base URL `https://api.contentsnare.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/approve-all-submitted-section-fields.md) for the provider-specific parameters and requirements.

