# Myphoner: Get Call Information

Retrieves details for a call from Myphoner.

```
POST https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/get-call-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Myphoner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/get-call-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/get-call-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "callId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callId` | number | yes | The Myphoner call ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "destinationNumber": "string",
      "duration": 1,
      "location": "string",
      "recordings": [
        {
          "startedAt": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com"
        }
      ],
      "startedAt": "2026-05-07T12:00:00.000Z",
      "userEmail": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinationNumber` | string |  |
| `duration` | number |  |
| `location` | string |  |
| `recordings` | array<object> |  |
| `recordings[].startedAt` | date |  |
| `recordings[].url` | string |  |
| `startedAt` | date |  |
| `userEmail` | string |  |

## Native endpoint

Through the native Myphoner API, this operation is `GET /calls/:callId` (base URL `https://{{credentials.subdomain}}.myphoner.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-information.md) for the provider-specific parameters and requirements.

