# Scalelist: Find Email

Finds a contact email in Scalelist.

```
POST https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scalelist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run', {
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
| `fullName` | string | no | Full name of the person to look up. |
| `firstName` | string | no | First name of the person to look up. |
| `lastName` | string | no | Last name of the person to look up. |
| `companyName` | string | no | Company name to help the lookup. |
| `companyWebsite` | string | no | Company website to help the lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "companyDomain": "string",
      "email": "ava@example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Lookup result identifier. |
| `companyDomain` | string | Company domain returned with the lookup result. |
| `email` | string | Email address returned by Scalelist. |
| `status` | string | Email verification status returned by Scalelist. |

## Native endpoint

Through the native Scalelist API, this operation is `GET /api/ext/finder/email` (base URL `https://app.scalelist.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-email.md) for the provider-specific parameters and requirements.

