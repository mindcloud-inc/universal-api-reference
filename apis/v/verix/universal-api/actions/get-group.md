# Verix: Get Group

Retrieves a credential group from Verix.

```
POST https://connect.mindcloud.co/v2/universal/apps/verix/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verix/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group_id": "894"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verix/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group_id": "894"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `group_id` | number | yes | Numeric Verix group ID. Example: `894`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "benefits": [
        {}
      ],
      "createTime": 1,
      "creatorId": 1,
      "description": "string",
      "extraParams": {},
      "id": 1,
      "issuedRecipient": 1,
      "name": "Ava Chen",
      "subjectSchema": {},
      "templateImageRelUrl": "https://example.com",
      "totalRecipient": 1,
      "types": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `benefits` | array<object> | Benefits associated with the group. |
| `createTime` | number | Unix timestamp when the group was created. |
| `creatorId` | number | User ID of the group creator. |
| `description` | string | Group description. |
| `extraParams` | object | Additional template parameters. |
| `id` | number | Unique identifier for the group. |
| `issuedRecipient` | number | Recipients already issued credentials. |
| `name` | string | Group name. |
| `subjectSchema` | object | Schema definition for the credential subject. |
| `templateImageRelUrl` | string | Relative URL of the template image. |
| `totalRecipient` | number | Total recipients in the group. |
| `types` | object | Additional type metadata. |

## Native endpoint

Through the native Verix API, this operation is `GET /v1/credentials/groups/:group_id/` (base URL `https://api.verix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

