# VoilaNorbert: Get Contact

Retrieves a single contact from VoilaNorbert.

```
POST https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoilaNorbert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The contact id to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {},
      "created": 1,
      "email": {},
      "id": 1,
      "lists": [
        {}
      ],
      "messages": [
        {}
      ],
      "name": "Ava Chen",
      "owner": {},
      "searching": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |
| `created` | number |  |
| `email` | object |  |
| `id` | number |  |
| `lists` | array<object> |  |
| `messages` | array<object> |  |
| `name` | string |  |
| `owner` | object |  |
| `searching` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native VoilaNorbert API, this operation is `GET /contacts/:id` (base URL `https://api.voilanorbert.com/2018-01-08`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

