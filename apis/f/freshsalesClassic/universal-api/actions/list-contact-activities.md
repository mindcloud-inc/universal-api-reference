# Freshsales Classic: List Contact Activities

Retrieves activities for a contact from Freshsales Classic.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-contact-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-contact-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "127081207857"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-contact-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "127081207857"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Freshsales contact id to inspect for timeline activities. Example: `127081207857`. |
| `include` | string | no | Optional embedded resources, such as user. Example: `user`. |
| `limit` | number | no | Maximum number of activities to return. Default: `10`. Example: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionableId": 1,
      "actionableType": "string",
      "actionData": {},
      "actionType": "string",
      "additionalTimelineInfo": {},
      "compositeId": "string",
      "createdAt": "string",
      "id": "string",
      "targetableId": 1,
      "targetableType": "string",
      "userActivity": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionableId` | number |  |
| `actionableType` | string |  |
| `actionData` | object |  |
| `actionType` | string |  |
| `additionalTimelineInfo` | object |  |
| `compositeId` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `targetableId` | number |  |
| `targetableType` | string |  |
| `userActivity` | boolean |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /contacts/:id/activities` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-activities.md) for the provider-specific parameters and requirements.

