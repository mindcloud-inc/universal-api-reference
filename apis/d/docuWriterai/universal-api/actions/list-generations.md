# DocuWriter.ai: List Generations



```
POST https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/list-generations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuWriter.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/list-generations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/list-generations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "filename": "Ava Chen",
      "generated": "string",
      "generatedByUserEmail": "ava@example.com",
      "generationType": "string",
      "tag": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the generation was created. |
| `filename` | string | Filename associated with the generation. |
| `generated` | string | Generated output content. |
| `generatedByUserEmail` | string | Email of the generating user. |
| `generationType` | string | Provider generation type code after transformation. |
| `tag` | string | Optional provider tag. |
| `updatedAt` | date | When the generation was last updated. |
| `uuid` | string | Generation UUID. |

## Native endpoint

Through the native DocuWriter.ai API, this operation is `GET /api/generations` (base URL `https://app.docuwriter.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generations.md) for the provider-specific parameters and requirements.

