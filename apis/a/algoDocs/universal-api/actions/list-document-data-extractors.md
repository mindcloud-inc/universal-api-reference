# AlgoDocs: List Document Data Extractors

Retrieves document data extractors from AlgoDocs.

```
POST https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/list-document-data-extractors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AlgoDocs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/list-document-data-extractors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/list-document-data-extractors/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Extractor ID. |
| `name` | string | Extractor name. |

## Native endpoint

Through the native AlgoDocs API, this operation is `GET /extractors` (base URL `https://api.algodocs.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-data-extractors.md) for the provider-specific parameters and requirements.

