# Avoma: Get Meeting Sentiments

Retrieves sentiments for a meeting from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-sentiments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-sentiments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meetingUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-sentiments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meetingUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `meetingUuid` | string | yes | Unique ID of the meeting for which sentiments will be fetched. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sentiment": 1,
      "sentimentRanges": [
        {
          "score": 1,
          "timeRange": [
            1
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sentiment` | number |  |
| `sentimentRanges[].score` | number |  |
| `sentimentRanges[].timeRange[]` | number |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/meeting_sentiments/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-meeting-sentiments.md) for the provider-specific parameters and requirements.

