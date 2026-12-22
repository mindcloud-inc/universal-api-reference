# DataBridge: Retrieve Chunks Grouped

Retrieves grouped document chunks from DataBridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/retrieve-chunks-grouped/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataBridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/retrieve-chunks-grouped/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/retrieve-chunks-grouped/run', {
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
      "chunks": [
        {}
      ],
      "groups": [
        {}
      ],
      "hasPadding": true,
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chunks` | array<object> |  |
| `groups` | array<object> |  |
| `hasPadding` | boolean |  |
| `totalResults` | number |  |

## Native endpoint

Through the native DataBridge API, this operation is `POST /retrieve/chunks/grouped` (base URL `https://api.morphik.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-chunks-grouped.md) for the provider-specific parameters and requirements.

