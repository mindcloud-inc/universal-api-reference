# Cryotos: List Public Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-public-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-public-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-public-templates/run', {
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
      "publicTemplateCategoryId": 1,
      "publicTemplateCategoryName": "Ava Chen",
      "slaTimeBreachInHours": 1,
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
| `publicTemplateCategoryId` | number |  |
| `publicTemplateCategoryName` | string |  |
| `slaTimeBreachInHours` | number |  |
| `templateType` | string |  |
| `updationDate` | string |  |
| `version` | number |  |
| `workflowId` | number |  |
| `workflowName` | string |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/publictemplates` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-templates.md) for the provider-specific parameters and requirements.

