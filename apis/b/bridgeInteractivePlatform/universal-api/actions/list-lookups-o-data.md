# Bridge Interactive Platform: List lookups (OData)

Retrieves lookup records from Bridge Interactive Platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-lookups-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge Interactive Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-lookups-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-lookups-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "test"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "LookupKey": "string",
      "LookupName": "Ava Chen",
      "LookupValue": "string",
      "ModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "ResourceName": "Ava Chen",
      "StandardLookupValue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `LookupKey` | string |  |
| `LookupName` | string |  |
| `LookupValue` | string |  |
| `ModificationTimestamp` | date |  |
| `ResourceName` | string |  |
| `StandardLookupValue` | string |  |

## Native endpoint

Through the native Bridge Interactive Platform API, this operation is `GET /OData/:dataset/Lookup` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lookups-o-data.md) for the provider-specific parameters and requirements.

