# MoreApp: Update Group Grant

Updates a group's grants in MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/update-group-grant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/update-group-grant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "groupId": "string",
    "operation": "string",
    "resourceId": "string",
    "resourceType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/update-group-grant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "groupId": "string",
      "operation": "string",
      "resourceId": "string",
      "resourceType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes |  |
| `roleId` | string | no |  |
| `groupId` | string | yes |  |
| `operation` | string | yes |  |
| `resourceId` | string | yes |  |
| `resourceType` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "resourceId": "string",
      "resourceType": "string",
      "roleId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number |  |
| `resourceId` | string |  |
| `resourceType` | string |  |
| `roleId` | string |  |

## Native endpoint

Through the native MoreApp API, this operation is `PATCH /api/v2/customers/{{customerId}}/groups/{{groupId}}/grants` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-group-grant.md) for the provider-specific parameters and requirements.

