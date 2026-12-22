# RingCentral: List Extension Phone Numbers

Retrieves phone numbers for a RingCentral extension.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-extension-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RingCentral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-extension-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "extensionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-extension-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "extensionId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes |  |
| `extensionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callerIdName": "Ava Chen",
      "country": {
        "id": "string",
        "name": "Ava Chen",
        "uri": "string"
      },
      "features": [
        "string"
      ],
      "id": 1,
      "location": "string",
      "paymentType": "string",
      "phoneNumber": "string",
      "primary": true,
      "status": "string",
      "type": "string",
      "uri": "string",
      "usageType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callerIdName` | string |  |
| `country.id` | string |  |
| `country.name` | string |  |
| `country.uri` | string |  |
| `features[]` | string |  |
| `id` | number |  |
| `location` | string |  |
| `paymentType` | string |  |
| `phoneNumber` | string |  |
| `primary` | boolean |  |
| `status` | string |  |
| `type` | string |  |
| `uri` | string |  |
| `usageType` | string |  |

## Native endpoint

Through the native RingCentral API, this operation is `GET restapi/v1.0/account/:accountId/extension/:extensionId/phone-number` (base URL `https://platform.ringcentral.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-extension-phone-numbers.md) for the provider-specific parameters and requirements.

