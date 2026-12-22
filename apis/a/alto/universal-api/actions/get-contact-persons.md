# Alto: Get Contact Persons

Retrieves contact persons from Alto by contact ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `contactId` | string | yes | Unique Alto contact identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "category": "string",
      "companyName": "Ava Chen",
      "id": "string",
      "people": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `category` | string |  |
| `companyName` | string |  |
| `id` | string |  |
| `people` | array<object> |  |

## Native endpoint

Through the native Alto API, this operation is `GET /contacts/:contactId/persons` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-persons.md) for the provider-specific parameters and requirements.

