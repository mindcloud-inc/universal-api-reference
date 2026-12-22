# TravelPerk: Get SCIM User

Retrieves a SCIM user from TravelPerk.

```
POST https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-scim-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TravelPerk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-scim-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scimUserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-scim-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scimUserId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scimUserId` | string | yes | The SCIM user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "externalId": "string",
      "groups": [
        {}
      ],
      "id": "string",
      "locale": "string",
      "meta": {},
      "name": {},
      "phoneNumbers": [
        {}
      ],
      "preferredLanguage": "string",
      "schemas": [
        "string"
      ],
      "title": "string",
      "urn:ietf:params:scim:schemas:extension:enterprise:2": {
        "0:User": {}
      },
      "urn:ietf:params:scim:schemas:extension:travelperk:2": {
        "0:User": {}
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
| `externalId` | string |  |
| `groups` | array<object> |  |
| `id` | string |  |
| `locale` | string |  |
| `meta` | object |  |
| `name` | object |  |
| `phoneNumbers` | array<object> |  |
| `preferredLanguage` | string |  |
| `schemas` | array<string> |  |
| `title` | string |  |
| `urn:ietf:params:scim:schemas:extension:enterprise:2.0:User` | object |  |
| `urn:ietf:params:scim:schemas:extension:travelperk:2.0:User` | object |  |
| `userName` | string |  |

## Native endpoint

Through the native TravelPerk API, this operation is `GET https://app.sandbox-travelperk.com/api/v2/scim/Users/:scimUserId` (base URL `https://api.sandbox-travelperk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scim-user.md) for the provider-specific parameters and requirements.

