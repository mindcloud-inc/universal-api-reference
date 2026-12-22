# Scalelist: Find Phone

Finds a contact phone number in Scalelist.

```
POST https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-phone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scalelist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-phone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-phone/run', {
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
| `linkedinProfileUrl` | string | no | LinkedIn profile URL of the person. |
| `linkedinId` | string | no | LinkedIn ID of the person. |
| `email` | string | no | Email address of the person. |
| `fullName` | string | no | Full name of the person to look up. |
| `firstName` | string | no | First name of the person to look up. |
| `lastName` | string | no | Last name of the person to look up. |
| `companyName` | string | no | Company name to help the lookup. |
| `companyWebsite` | string | no | Company website to help the lookup. |
| `jobTitle` | string | no | Job title of the person. |
| `city` | string | no | City of the person. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "phone": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `phone` | string | Phone number returned by Scalelist. |
| `status` | string | Phone lookup status returned by Scalelist. |

## Native endpoint

Through the native Scalelist API, this operation is `GET /api/ext/finder/phone` (base URL `https://app.scalelist.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-phone.md) for the provider-specific parameters and requirements.

