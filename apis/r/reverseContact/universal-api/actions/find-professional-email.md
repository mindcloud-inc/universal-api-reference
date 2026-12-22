# Reverse Contact: Find Professional Email



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/find-professional-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/find-professional-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/find-professional-email/run', {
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
| `url` | string | no | Social profile URL to use for email discovery. |
| `firstName` | string | no | Person first name for name-and-company lookup. |
| `lastName` | string | no | Person last name for name-and-company lookup. |
| `fullName` | string | no | Full name alternative to first and last name. |
| `companyDomain` | string | no | Company domain for name-and-company lookup. |
| `webhookUrl` | string | no | HTTPS callback URL for async results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alternatives": [
        "string"
      ],
      "email": "ava@example.com",
      "full_name": "Ava Chen",
      "validation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternatives[]` | string |  |
| `email` | string |  |
| `full_name` | string |  |
| `validation` | string |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/contact/email` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-professional-email.md) for the provider-specific parameters and requirements.

