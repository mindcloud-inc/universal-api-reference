# CloudFill: List PDFs

Retrieves available PDFs from your CloudFill account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/list-pdfs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudFill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/list-pdfs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/list-pdfs/run', {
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
      "createdAt": 1,
      "fileName": "Ava Chen",
      "key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Creation time in milliseconds since epoch. |
| `fileName` | string | Stored PDF file name. |
| `key` | string | CloudFill PDF template key. |

## Native endpoint

Through the native CloudFill API, this operation is `GET /api/meta/pdf/` (base URL `https://api.cloudfill.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pdfs.md) for the provider-specific parameters and requirements.

