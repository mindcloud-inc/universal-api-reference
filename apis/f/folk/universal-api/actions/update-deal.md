# folk: Update Deal

Updates an existing deal in folk.

```
POST https://connect.mindcloud.co/v2/universal/apps/folk/actions/update-deal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a folk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/folk/actions/update-deal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "objectType": "Deals",
    "objectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/folk/actions/update-deal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "objectType": "Deals",
      "objectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The group ID that owns the deal object field. |
| `objectType` | string | yes | The exact deal object type name from group custom fields, such as Deals. Default: `Deals`. |
| `objectId` | string | yes | The ID of the deal object to update. |
| `name` | string | no | The updated display name of the deal. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companies": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {},
      "customFieldValues": {},
      "id": "string",
      "name": "Ava Chen",
      "people": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies` | array<object> |  |
| `createdAt` | date |  |
| `createdBy` | object |  |
| `customFieldValues` | object |  |
| `id` | string |  |
| `name` | string |  |
| `people` | array<object> |  |

## Native endpoint

Through the native folk API, this operation is `PATCH /v1/groups/:groupId/:objectType/:objectId` (base URL `https://api.folk.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-deal.md) for the provider-specific parameters and requirements.

