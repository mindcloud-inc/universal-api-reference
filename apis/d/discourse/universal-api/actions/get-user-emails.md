# Discourse: Get User Emails

Retrieves a Discourse user's email addresses.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-user-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-user-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-user-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Discourse username. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associated_accounts": [
        {}
      ],
      "email": "ava@example.com",
      "secondary_emails": [
        {}
      ],
      "unconfirmed_emails": [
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
| `associated_accounts` | array<object> |  |
| `email` | string |  |
| `secondary_emails` | array<object> |  |
| `unconfirmed_emails` | array<object> |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /u/:username/emails.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-emails.md) for the provider-specific parameters and requirements.

