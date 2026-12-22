# SuperSend: Bulk Import Contacts

Creates multiple contacts in SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/bulk-import-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/bulk-import-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contacts[]": [
      {}
    ],
    "teamId": "string",
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/bulk-import-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contacts[]": [{}],
      "teamId": "string",
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contacts[]` | array<object> | yes |  |
| `contacts[].email` | string | no |  |
| `contacts[].linkedinUrl` | string | no |  |
| `contacts[].twitter` | string | no |  |
| `contacts[].firstName` | string | no |  |
| `contacts[].lastName` | string | no |  |
| `contacts[].companyName` | string | no |  |
| `contacts[].title` | string | no |  |
| `contacts[].phone` | string | no |  |
| `contacts[].city` | string | no |  |
| `contacts[].state` | string | no |  |
| `contacts[].country` | string | no |  |
| `contacts[].industry` | string | no |  |
| `contacts[].companyUrl` | string | no |  |
| `contacts[].note` | string | no |  |
| `contacts[].oneLiner` | string | no |  |
| `contacts[].custom` | object | no |  |
| `teamId` | string | yes |  |
| `campaignId` | string | yes |  |
| `validateEmails` | boolean | no | When true, runs email verification on imported contacts (consumes credits). Default false to avoid surprise billing. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_count": 1,
      "message": "string",
      "status": "string",
      "upload_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_count` | number |  |
| `message` | string |  |
| `status` | string |  |
| `upload_id` | string |  |

## Native endpoint

Through the native SuperSend API, this operation is `POST /contacts/bulk` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-import-contacts.md) for the provider-specific parameters and requirements.

