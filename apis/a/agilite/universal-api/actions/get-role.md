# Agilite: Get Role

Retrieves responsible users from Agilite by role and conditional level.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agilite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roleNames": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roleNames": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roleNames` | string | yes | Role name(s) to query, separated by commas when using multiple roles. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conditionalLevels` | string | no | Optional conditional levels for role lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responsibleUsers": [
        "string"
      ],
      "roleIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responsibleUsers` | array<string> | Responsible users returned for the requested roles. |
| `roleIds` | array<string> | Role IDs returned for the requested role names. |

## Native endpoint

Through the native Agilite API, this operation is `POST /roles/getRole` (base URL `https://api.agilite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-role.md) for the provider-specific parameters and requirements.

