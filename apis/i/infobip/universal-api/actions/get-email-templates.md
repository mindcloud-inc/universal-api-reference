# Infobip: Get Email Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-templates/run', {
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
| `page` | number | no | Identifies a specific page number from which to retrieve the email template details. |
| `size` | number | no | Identifies the maximum number of email templates returned in the list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paging": {
        "page": 1,
        "size": 1,
        "totalPages": 1,
        "totalResults": 1
      },
      "results": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": 1,
        "imagePreviewUrl": "https://example.com",
        "name": "Ava Chen",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paging` | object |  |
| `paging.page` | number |  |
| `paging.size` | number |  |
| `paging.totalPages` | number |  |
| `paging.totalResults` | number |  |
| `results` | array<object> |  |
| `results.createdAt` | date |  |
| `results.id` | number |  |
| `results.imagePreviewUrl` | string |  |
| `results.name` | string |  |
| `results.updatedAt` | date |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /email/1/templates` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-templates.md) for the provider-specific parameters and requirements.

