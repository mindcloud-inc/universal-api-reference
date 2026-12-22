# SendX: Get Campaign Report



```
POST https://connect.mindcloud.co/v2/universal/apps/sendX/actions/get-campaign-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendX/actions/get-campaign-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendX/actions/get-campaign-report/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | no | The SendX campaign identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounceContactCount": 1,
      "campaign": "string",
      "clickedContactCount": 1,
      "clickedUniqueContactCount": 1,
      "linkStats": {},
      "openedContactCount": 1,
      "openedUniqueContactCount": 1,
      "repliedContactCount": 1,
      "sentContactCount": 1,
      "spamContactCount": 1,
      "unsubscribeContactCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceContactCount` | number |  |
| `campaign` | string |  |
| `clickedContactCount` | number |  |
| `clickedUniqueContactCount` | number |  |
| `linkStats` | object |  |
| `openedContactCount` | number |  |
| `openedUniqueContactCount` | number |  |
| `repliedContactCount` | number |  |
| `sentContactCount` | number |  |
| `spamContactCount` | number |  |
| `unsubscribeContactCount` | number |  |

## Native endpoint

Through the native SendX API, this operation is `GET /report/campaign/:identifier` (base URL `https://api.sendx.io/api/v1/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-report.md) for the provider-specific parameters and requirements.

