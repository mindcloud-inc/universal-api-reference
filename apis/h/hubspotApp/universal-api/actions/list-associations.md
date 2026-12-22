# HubSpot: List Associations

Retrieves associations for a HubSpot record.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-associations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-associations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromObject": "string",
    "objectId": "string",
    "toObjectType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-associations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromObject": "string",
      "objectId": "string",
      "toObjectType": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromObject` | string | yes | The source object type. |
| `objectId` | string | yes | The source record ID. |
| `toObjectType` | string | yes | The associated target object type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associationTypes": [
        {}
      ],
      "toObjectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associationTypes` | array<object> | The association type details returned by HubSpot. |
| `toObjectId` | number | The associated record ID. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v4/objects/:fromObject/:objectId/associations/:toObjectType` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-associations.md) for the provider-specific parameters and requirements.

