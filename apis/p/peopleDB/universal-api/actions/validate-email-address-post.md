# PeopleDB: Validate Email Address via POST

Validates an email address in PeopleDB via POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/validate-email-address-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PeopleDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/validate-email-address-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "e.g. user@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/validate-email-address-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "e.g. user@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Email address to validate. Example: `e.g. user@example.com`. |
| `smtpTimeout` | number | no | SMTP check timeout in seconds. Example: `Default 10 seconds`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checks": {},
      "classification": "string",
      "email": "ava@example.com",
      "errors": [
        "string"
      ],
      "score": 1,
      "scoreDetails": {},
      "valid": true,
      "warnings": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checks` | object |  |
| `classification` | string |  |
| `email` | string |  |
| `errors` | array<string> |  |
| `score` | number |  |
| `scoreDetails` | object |  |
| `valid` | boolean |  |
| `warnings` | array<string> |  |

## Native endpoint

Through the native PeopleDB API, this operation is `POST /email_verifications` (base URL `https://peopledb.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email-address-post.md) for the provider-specific parameters and requirements.

