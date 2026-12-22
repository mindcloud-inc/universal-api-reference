# CoordinateHQ: List Project Group



```
POST https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-project-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoordinateHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-project-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-project-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes |  |
| `lastModifiedDate` | string | no |  |
| `sort` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customers": [
        {
          "customerId": "string",
          "customerName": "Ava Chen"
        }
      ],
      "entityType": "string",
      "entityUrl": "https://example.com",
      "groupCompletedDt": {},
      "groupId": "string",
      "groupTargetDate": {},
      "groupTitle": "string",
      "lastModifiedDt": "string",
      "projectId": "string",
      "projectName": "Ava Chen",
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customers[].customerId` | string |  |
| `customers[].customerName` | string |  |
| `entityType` | string |  |
| `entityUrl` | string |  |
| `groupCompletedDt` | object |  |
| `groupId` | string |  |
| `groupTargetDate` | object |  |
| `groupTitle` | string |  |
| `lastModifiedDt` | string |  |
| `projectId` | string |  |
| `projectName` | string |  |
| `vendorId` | string |  |

## Native endpoint

Through the native CoordinateHQ API, this operation is `GET /projects/:projectId/group` (base URL `https://app.coordinatehq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-group.md) for the provider-specific parameters and requirements.

