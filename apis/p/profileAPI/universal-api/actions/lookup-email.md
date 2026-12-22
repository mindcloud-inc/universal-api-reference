# profileAPI: Lookup Email

Finds an email contact in profileAPI by person details.

```
POST https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/lookup-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a profileAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/lookup-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/lookup-email/run', {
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
| `id` | string | no | Person UUID option for email lookup. Example: `9e6a55b258ef11edb8780242ac120002`. |
| `firstName` | string | no | First-name field for name plus website email lookup. Example: `Joe`. |
| `lastName` | string | no | Last-name field for name plus website email lookup. Example: `Doe`. |
| `website` | string | no | Company website for name plus website email lookup. Example: `https://acme.com`. |
| `linkedInUrl` | string | no | LinkedIn profile URL lookup option. Example: `https://linkedin.com/in/joedoe`. |
| `type` | list | no | Email type to return: professional or personal. One of: `0`, `1`. Default: `professional`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "lastValidatedAt": "2026-05-07T12:00:00.000Z",
      "scoreValue": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `lastValidatedAt` | date |  |
| `scoreValue` | number |  |
| `type` | string |  |

## Native endpoint

Through the native profileAPI API, this operation is `POST /email-contacts/lookup` (base URL `https://api.profileapi.com/2024-03-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-email.md) for the provider-specific parameters and requirements.

