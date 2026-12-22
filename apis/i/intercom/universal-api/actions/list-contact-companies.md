# Intercom: List Contact Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/intercom/actions/list-contact-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intercom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intercom/actions/list-contact-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intercom/actions/list-contact-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | Intercom contact identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        "string"
      ],
      "pages": {
        "next": "string",
        "page": 1,
        "perPage": 1,
        "totalPages": 1,
        "type": "string"
      },
      "totalCount": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<string> |  |
| `pages` | object |  |
| `pages.next` | string |  |
| `pages.page` | number |  |
| `pages.perPage` | number |  |
| `pages.totalPages` | number |  |
| `pages.type` | string |  |
| `totalCount` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Intercom API, this operation is `GET /contacts/:contact_id/companies` (base URL `https://api.intercom.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-companies.md) for the provider-specific parameters and requirements.

