# Google Workspace Admin: List Organizational Units

Retrieves organizational units from Google Workspace Admin.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-organizational-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Workspace Admin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-organizational-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "my_customer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-organizational-units/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "my_customer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Workspace customer identifier. Use my_customer for the current tenant. Default: `my_customer`. |
| `orgUnitPath` | string | no | Optional parent organizational unit path to list from. |
| `type` | string | no | Whether to return children only or all nested org units. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "etag": "string",
      "kind": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `etag` | string |  |
| `kind` | string |  |

## Native endpoint

Through the native Google Workspace Admin API, this operation is `GET /admin/directory/v1/customer/:customerId/orgunits` (base URL `https://admin.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organizational-units.md) for the provider-specific parameters and requirements.

