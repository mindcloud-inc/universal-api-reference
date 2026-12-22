# Doctly: Update Extractor



```
POST https://connect.mindcloud.co/v2/universal/apps/doctly/actions/update-extractor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doctly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doctly/actions/update-extractor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extractorId": "987fcdeb-a654-3210-9876-543210987654"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doctly/actions/update-extractor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extractorId": "987fcdeb-a654-3210-9876-543210987654"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extractorId` | string | yes | Unique extractor UUID to update. Example: `987fcdeb-a654-3210-9876-543210987654`. |
| `name` | string | no | New display name for the extractor. Example: `Invoice Parser v2`. |
| `slug` | string | no | New unique URL-friendly slug for the extractor. Example: `invoice-parser-v2`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Doctly API returns.

## Native endpoint

Through the native Doctly API, this operation is `PUT /e/:extractorId` (base URL `https://api.doctly.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-extractor.md) for the provider-specific parameters and requirements.

