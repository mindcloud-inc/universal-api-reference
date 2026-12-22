# ECI Bolt: List Communities



```
POST https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-communities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECI Bolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-communities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-communities/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `refreshToken` | string | no | Token used to get the changed communities, returned on the last page of the communities. You should only send the refresh_token or the next_batch. |
| `refresh` | string | no | Return only directly changed records when value is "self" |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "city": "string",
      "customer": "string",
      "emailConfirmationToSupervisor": true,
      "etag": "string",
      "externalId": "string",
      "id": 1,
      "mapLocation": "string",
      "name": "Ava Chen",
      "office": "string",
      "projectManager": "string",
      "security": true,
      "shortDescription": "string",
      "supervisor": "string",
      "underWarranty": true,
      "warranties": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `city` | string |  |
| `customer` | string |  |
| `emailConfirmationToSupervisor` | boolean |  |
| `etag` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `mapLocation` | string |  |
| `name` | string |  |
| `office` | string |  |
| `projectManager` | string |  |
| `security` | boolean |  |
| `shortDescription` | string |  |
| `supervisor` | string |  |
| `underWarranty` | boolean |  |
| `warranties` | string |  |

## Native endpoint

Through the native ECI Bolt API, this operation is `GET /open/v1/communities` (base URL `https://app.bolttech.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-communities.md) for the provider-specific parameters and requirements.

