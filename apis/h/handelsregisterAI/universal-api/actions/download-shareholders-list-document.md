# Handelsregister AI: Download Shareholders List Document

Retrieves a shareholders list document from Handelsregister AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/download-shareholders-list-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handelsregister AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/download-shareholders-list-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "20a1510e88cd2e9b166db4d0bc5d563d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/download-shareholders-list-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "20a1510e88cd2e9b166db4d0bc5d563d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | Unique company entity ID from search results. Example: `20a1510e88cd2e9b166db4d0bc5d563d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | PDF bytes returned by the provider. |
| `type` | string | Raw response wrapper type. |

## Native endpoint

Through the native Handelsregister AI API, this operation is `GET /fetch-document` (base URL `https://handelsregister.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-shareholders-list-document.md) for the provider-specific parameters and requirements.

