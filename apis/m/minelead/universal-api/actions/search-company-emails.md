# Minelead: Search Company Emails

Finds company emails in Minelead by domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/minelead/actions/search-company-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Minelead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minelead/actions/search-company-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minelead/actions/search-company-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Company domain to search for emails. |
| `name` | string | no | Company name when searching without a domain. |
| `maxEmails` | number | no | Maximum number of emails to display. |
| `generic` | boolean | no | Only return generic emails. |
| `lightMode` | boolean | no | Only display already found emails. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "emails": [
        {}
      ],
      "extensive": true,
      "name": "Ava Chen",
      "pattern": "string",
      "status": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `emails` | array<object> |  |
| `extensive` | boolean |  |
| `name` | string |  |
| `pattern` | string |  |
| `status` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native Minelead API, this operation is `GET /search` (base URL `https://api.minelead.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-company-emails.md) for the provider-specific parameters and requirements.

