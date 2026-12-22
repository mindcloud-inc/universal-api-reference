# Formitize: Get Client

Retrieves a client from Formitize.

```
POST https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formitize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-client/run', {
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
| `clientId` | string | no | Formitize client ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingName": "Ava Chen",
      "contact": [
        {}
      ],
      "id": "string",
      "location": [
        {}
      ],
      "primaryAddress": "string",
      "primaryAddressID": "string",
      "primaryContactEmail": "ava@example.com",
      "primaryContactID": "string",
      "primaryContactName": "Ava Chen",
      "primaryContactPhone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingName` | string |  |
| `contact` | array<object> |  |
| `id` | string |  |
| `location` | array<object> |  |
| `primaryAddress` | string |  |
| `primaryAddressID` | string |  |
| `primaryContactEmail` | string |  |
| `primaryContactID` | string |  |
| `primaryContactName` | string |  |
| `primaryContactPhone` | string |  |

## Native endpoint

Through the native Formitize API, this operation is `GET /crm/client/:clientID` (base URL `https://service.formitize.com/api/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

