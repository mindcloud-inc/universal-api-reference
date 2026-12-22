# Sarbacane: Add Contact

Creates a new contact in Sarbacane.

```
POST https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/add-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sarbacane `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/add-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/add-contact/run', {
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
| `email` | string | no | Contact email address. |
| `listId` | string | no | Sarbacane list ID. |
| `phone` | string | no | Contact phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "0": "string",
      "1": "string",
      "2": "string",
      "3": "string",
      "4": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `0` | string | Created contact ID. |
| `1` | string | Created timestamp. |
| `2` | string | Updated timestamp. |
| `3` | string | Contact email. |
| `4` | string | Contact phone. |

## Native endpoint

Through the native Sarbacane API, this operation is `POST /lists/{listId}/contacts` (base URL `https://api.sarbacane.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-contact.md) for the provider-specific parameters and requirements.

