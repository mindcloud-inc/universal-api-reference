# CircleCI: Create Organization Group



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-organization-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-organization-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "org_id": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-organization-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "org_id": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | The group description. |
| `name` | string | yes | The group name. |
| `org_id` | string | yes | The CircleCI organization UUID. Default: `afbcafd1-31ea-4324-bc26-bf5d7e8e3e16`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `POST /organizations/:org_id/groups` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-organization-group.md) for the provider-specific parameters and requirements.

