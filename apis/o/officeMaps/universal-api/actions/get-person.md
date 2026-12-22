# OfficeMaps: Get Person

Retrieves a person from OfficeMaps by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeMaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personId` | string | yes | The OfficeMaps person UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultDepartmentId": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstName": "Ava",
      "isDisabled": true,
      "lastName": "Chen",
      "personId": "string",
      "personTypeId": 1,
      "personTypeName": "Ava Chen",
      "position": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultDepartmentId` | string | Default department UUID. |
| `displayName` | string | Display name. |
| `email` | string | Email address. |
| `firstName` | string | First name. |
| `isDisabled` | boolean | Whether the person is disabled. |
| `lastName` | string | Last name. |
| `personId` | string | Person UUID. |
| `personTypeId` | number | Person type identifier. |
| `personTypeName` | string | Person type name. |
| `position` | string | Job title or position. |
| `userName` | string | User name. |

## Native endpoint

Through the native OfficeMaps API, this operation is `GET /v1/person/:personId` (base URL `https://api.officemaps.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

