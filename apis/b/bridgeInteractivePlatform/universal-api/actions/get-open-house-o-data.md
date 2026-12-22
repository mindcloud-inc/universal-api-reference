# Bridge Interactive Platform: Get open house (OData)

Retrieves an open house from Bridge Interactive Platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-open-house-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge Interactive Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-open-house-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test",
    "OpenHouseKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-open-house-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "test",
      "OpenHouseKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code. This tenant was validated against dataset test. Default: `test`. |
| `OpenHouseKey` | string | yes | OData open house identifier from Bridge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ListingKey": "string",
      "OpenHouseDate": "2026-05-07T12:00:00.000Z",
      "OpenHouseEndTime": "2026-05-07T12:00:00.000Z",
      "OpenHouseKey": "string",
      "OpenHouseStartTime": "2026-05-07T12:00:00.000Z",
      "ShowingAgentKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ListingKey` | string |  |
| `OpenHouseDate` | date |  |
| `OpenHouseEndTime` | date |  |
| `OpenHouseKey` | string |  |
| `OpenHouseStartTime` | date |  |
| `ShowingAgentKey` | string |  |

## Native endpoint

Through the native Bridge Interactive Platform API, this operation is `GET /OData/:dataset/OpenHouse(':OpenHouseKey')` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-open-house-o-data.md) for the provider-specific parameters and requirements.

