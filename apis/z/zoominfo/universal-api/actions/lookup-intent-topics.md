# Zoominfo: Lookup Intent Topics

Retrieves intent topics from ZoomInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/lookup-intent-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/lookup-intent-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/lookup-intent-topics/run', {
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
      "topicDetails": [
        {
          "category": "string",
          "department": "string",
          "description": "string",
          "jobFunction": "string",
          "topic": "string"
        }
      ],
      "topics": [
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
| `topicDetails[].category` | string |  |
| `topicDetails[].department` | string |  |
| `topicDetails[].description` | string |  |
| `topicDetails[].jobFunction` | string |  |
| `topicDetails[].topic` | string |  |
| `topics[]` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `GET lookup/intent/topics` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-intent-topics.md) for the provider-specific parameters and requirements.

