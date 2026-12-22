# Routee: Retrieve the account's contact labels

Retrieves the account's contact labels from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-accounts-contact-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-accounts-contact-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-the-accounts-contact-labels/run', {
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
      "age": "string",
      "country": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "mobile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | string |  |
| `country` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `mobile` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /contacts/labels/my` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-the-accounts-contact-labels.md) for the provider-specific parameters and requirements.

