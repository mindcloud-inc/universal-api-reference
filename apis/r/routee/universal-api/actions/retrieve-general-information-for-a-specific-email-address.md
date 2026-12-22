# Routee: Retrieve general information for a specific email address

Retrieves general information for a specific email address from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-general-information-for-a-specific-email-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-general-information-for-a-specific-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-general-information-for-a-specific-email-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email to retrieve information |

## Response

```json
{
  "success": true,
  "data": [
    {
      "book_id": "string",
      "email": "ava@example.com",
      "status": "string",
      "variables": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `book_id` | string |  |
| `email` | string |  |
| `status` | string |  |
| `variables[]` | array<object> |  |
| `variables[].name` | string |  |
| `variables[].type` | string |  |
| `variables[].value` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /emails/:email` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-general-information-for-a-specific-email-address.md) for the provider-specific parameters and requirements.

