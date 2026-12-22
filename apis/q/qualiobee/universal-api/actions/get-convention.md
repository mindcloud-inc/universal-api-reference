# Qualiobee: Get Convention

Retrieves a convention from Qualiobee.

```
POST https://connect.mindcloud.co/v2/universal/apps/qualiobee/actions/get-convention/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qualiobee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qualiobee/actions/get-convention/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationUuid": "string",
    "conventionUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qualiobee/actions/get-convention/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationUuid": "string",
      "conventionUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationUuid` | string | yes | The Qualiobee organization UUID used in the request path |
| `conventionUuid` | string | yes | The uuid of the convention to fetch |
| `withDeleted` | boolean | no | Include deleted conventions in the response Default: `false`. |
| `relations` | list<string> | no | Related entities to include in the convention response Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "customer": {},
      "deleteDate": "2026-05-07T12:00:00.000Z",
      "isDisabled": true,
      "isSigned": true,
      "pricing": {},
      "session": {},
      "updateDate": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date | The date when the convention was created |
| `customer` | object | The customer linked to the convention when requested |
| `deleteDate` | date | The date when the convention was deleted |
| `isDisabled` | boolean | Whether the convention file is disabled for the customer in the learning session or not |
| `isSigned` | boolean | Whether the convention file is signed or not |
| `pricing` | object | The pricing details linked to the convention when requested |
| `session` | object | The learning session linked to the convention when requested |
| `updateDate` | date | The last date when the convention was updated |
| `uuid` | string | The uuid of the convention |

## Native endpoint

Through the native Qualiobee API, this operation is `GET /:organizationUuid/convention/:conventionUuid` (base URL `https://app.qualiobee.fr/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-convention.md) for the provider-specific parameters and requirements.

