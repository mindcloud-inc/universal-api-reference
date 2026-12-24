# ServiceTitan: Update Location Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `memo` | string | no | Short description about this contact, for example, “work #” or “Owner’s daughter - Kelly” |
| `contactId` | string | yes | ID of the location's contact method |
| `type` | string | no | Phone, MobilePhone, Email, or Fax |
| `value` | string | no | The email, phone number, or fax number for the contact |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "string",
      "id": 1,
      "memo": "string",
      "modifiedOn": "string",
      "phoneSettings": {},
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | string |  |
| `id` | number |  |
| `memo` | string |  |
| `modifiedOn` | string |  |
| `phoneSettings` | object |  |
| `type` | string |  |
| `value` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `PATCH crm/v2/tenant/{{credentials.tenant}}/locations/:id/contacts/:contactId` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-location-contact.md) for the provider-specific parameters and requirements.

