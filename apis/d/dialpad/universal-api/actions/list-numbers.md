# Dialpad: List Numbers

Retrieves company phone numbers from Dialpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dialpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-numbers/run', {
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
| `status` | string | no | Filter numbers by Dialpad status. Example: `active`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Pagination cursor from a previous Dialpad numbers response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "areaCode": "string",
      "companyId": "string",
      "number": "string",
      "officeId": "string",
      "status": "string",
      "targetId": "string",
      "targetType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `areaCode` | string |  |
| `companyId` | string |  |
| `number` | string |  |
| `officeId` | string |  |
| `status` | string |  |
| `targetId` | string |  |
| `targetType` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dialpad API, this operation is `GET /numbers` (base URL `https://dialpad.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-numbers.md) for the provider-specific parameters and requirements.

