# Sakari SMS: Get Lead Form Conversion Data

Retrieves lead form conversion data from Sakari SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-conversion-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sakari SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-conversion-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-conversion-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes |  |
| `start` | string | no | General search term that specifies start date |
| `end` | string | no | General search term that specifies end date |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "country": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
        "mobile": "string"
      },
      "id": "string",
      "ip": "string",
      "pageUrl": "https://example.com",
      "submitted": "2026-05-07T12:00:00.000Z",
      "submittedFields": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | object |  |
| `contact.country` | string |  |
| `contact.email` | string |  |
| `contact.firstName` | string |  |
| `contact.id` | string |  |
| `contact.lastName` | string |  |
| `contact.mobile` | string |  |
| `id` | string |  |
| `ip` | string |  |
| `pageUrl` | string |  |
| `submitted` | date |  |
| `submittedFields` | string |  |

## Native endpoint

Through the native Sakari SMS API, this operation is `GET /v1/accounts/:accountId/forms/:formId/conversions` (base URL `https://api.sakari.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead-form-conversion-data.md) for the provider-specific parameters and requirements.

