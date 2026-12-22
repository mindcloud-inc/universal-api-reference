# Murf Dub: List Destination Languages

Retrieves destination languages from Murf Dub.

```
POST https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-destination-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Murf Dub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-destination-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-destination-languages/run', {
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
      "language": "string",
      "locale": "string",
      "supports": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `language` | string |  |
| `locale` | string |  |
| `supports` | array<string> |  |

## Native endpoint

Through the native Murf Dub API, this operation is `GET /v1/murfdub/list-destination-languages` (base URL `https://api.murf.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-destination-languages.md) for the provider-specific parameters and requirements.

