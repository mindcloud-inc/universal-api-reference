# RingCentral: List Company Phone Numbers

Retrieves company phone numbers from RingCentral.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-company-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RingCentral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-company-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-company-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "callerIdName": "Ava Chen",
      "extension": {
        "extensionNumber": "string",
        "id": 1,
        "uri": "string"
      },
      "id": 1,
      "location": "string",
      "paymentType": "string",
      "phoneNumber": "string",
      "primary": true,
      "status": "string",
      "type": "string",
      "uri": "string",
      "usageType": "string",
      "vanityPattern": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callerIdName` | string |  |
| `extension.extensionNumber` | string |  |
| `extension.id` | number |  |
| `extension.uri` | string |  |
| `id` | number |  |
| `location` | string |  |
| `paymentType` | string |  |
| `phoneNumber` | string |  |
| `primary` | boolean |  |
| `status` | string |  |
| `type` | string |  |
| `uri` | string |  |
| `usageType` | string |  |
| `vanityPattern` | string |  |

## Native endpoint

Through the native RingCentral API, this operation is `GET restapi/v1.0/account/:accountId/phone-number` (base URL `https://platform.ringcentral.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-company-phone-numbers.md) for the provider-specific parameters and requirements.

