# SparkPost: Retrieve Suppression Summary



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-suppression-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-suppression-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-suppression-summary/run', {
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
      "bounceRule": 1,
      "compliance": 1,
      "listUnsubscribe": 1,
      "manuallyAdded": 1,
      "spamComplaint": 1,
      "total": 1,
      "unsubscribeLink": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceRule` | number |  |
| `compliance` | number |  |
| `listUnsubscribe` | number |  |
| `manuallyAdded` | number |  |
| `spamComplaint` | number |  |
| `total` | number |  |
| `unsubscribeLink` | number |  |

## Native endpoint

Through the native SparkPost API, this operation is `GET /suppression-list/summary` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-suppression-summary.md) for the provider-specific parameters and requirements.

