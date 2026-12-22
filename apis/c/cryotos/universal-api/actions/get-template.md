# Cryotos: Get Template



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "checkinType": "string",
      "creationDate": "string",
      "description": "string",
      "dummyDescription": "string",
      "id": 1,
      "name": "Ava Chen",
      "reportQuerySchema": "string",
      "slaTimeBreachInHours": 1,
      "templateJson": "string",
      "templateType": "string",
      "updationDate": "string",
      "version": 1,
      "workflowId": 1,
      "workflowName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `checkinType` | string |  |
| `creationDate` | string |  |
| `description` | string |  |
| `dummyDescription` | string |  |
| `id` | number |  |
| `name` | string |  |
| `reportQuerySchema` | string |  |
| `slaTimeBreachInHours` | number |  |
| `templateJson` | string |  |
| `templateType` | string |  |
| `updationDate` | string |  |
| `version` | number |  |
| `workflowId` | number |  |
| `workflowName` | string |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/templates/:id` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

