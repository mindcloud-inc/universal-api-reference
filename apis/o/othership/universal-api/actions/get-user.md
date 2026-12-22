# Othership: Get User

Retrieves a specific user from Othership.

```
POST https://connect.mindcloud.co/v2/universal/apps/othership/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Othership `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/othership/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/othership/actions/get-user/run', {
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
| `id` | string | yes | The SCIM user identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attributes` | string | no | Comma-separated SCIM attributes to include in the response. |
| `excludedAttributes` | string | no | Comma-separated SCIM attributes to omit from the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "displayName": "Ava Chen",
      "emails": [
        {
          "value": "ava@example.com"
        }
      ],
      "externalId": "string",
      "id": "string",
      "meta": {
        "resourceType": "string"
      },
      "name": {
        "familyName": "Ava Chen",
        "givenName": "Ava Chen"
      },
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `displayName` | string |  |
| `emails[].value` | string |  |
| `externalId` | string |  |
| `id` | string |  |
| `meta.resourceType` | string |  |
| `name.familyName` | string |  |
| `name.givenName` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native Othership API, this operation is `GET /Users/:id` (base URL `https://hwms-api.othership.com/api/v1/azure/scim`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

