# Automatic Data Extraction: Get Zyte API Stats

Retrieves Zyte API usage stats from Automatic Data Extraction.

```
POST https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/get-zyte-api-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Automatic Data Extraction `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/get-zyte-api-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/get-zyte-api-stats/run', {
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
      "date": {},
      "organization_id": {},
      "requests": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | object |  |
| `organization_id` | object |  |
| `requests` | object |  |

## Native endpoint

Through the native Automatic Data Extraction API, this operation is `GET https://zyte-api-stats.zyte.com/api/stats` (base URL `https://api.zyte.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-zyte-api-stats.md) for the provider-specific parameters and requirements.

