# NextLead: Find Contact

Finds a contact in NextLead by email or LinkedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/find-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextLead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/find-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/find-contact/run', {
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
| `email` | string | no | Contact email address to find. |
| `linkedinUrl` | string | no | LinkedIn URL used when email is not provided. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "found": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `found` | boolean |  |

## Native endpoint

Through the native NextLead API, this operation is `POST /api/v2/receive/contact/find-contact` (base URL `https://dashboard.nextlead.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-contact.md) for the provider-specific parameters and requirements.

