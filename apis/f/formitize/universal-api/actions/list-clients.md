# Formitize: List Clients

Retrieves clients from Formitize.

```
POST https://connect.mindcloud.co/v2/universal/apps/formitize/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formitize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formitize/actions/list-clients/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "billingName": "Ava Chen",
      "cachedata": [
        {}
      ],
      "clientID": "string",
      "clientType": "string",
      "contactID": "string",
      "dateCreated": "string",
      "dateModified": "string",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "latestNote": "string",
      "name": "Ava Chen",
      "primaryAddress": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingName` | string |  |
| `cachedata` | array<object> |  |
| `clientID` | string |  |
| `clientType` | string |  |
| `contactID` | string |  |
| `dateCreated` | string |  |
| `dateModified` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `latestNote` | string |  |
| `name` | string |  |
| `primaryAddress` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Formitize API, this operation is `GET /crm/client/list/` (base URL `https://service.formitize.com/api/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

