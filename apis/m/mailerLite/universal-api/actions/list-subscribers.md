# MailerLite: List Subscribers

Retrieves a page of subscribers from MailerLite.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerLite `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Number of subscribers per page (up to 100). Default: `25`. |
| `page` | number | no | Page number to fetch. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickRate": 1,
      "clicksCount": 1,
      "createdAt": "string",
      "email": "ava@example.com",
      "fields": {
        "city": {},
        "company": {},
        "country": {},
        "lastName": {},
        "mcField20260302202529": {},
        "mcField20260302202809": {},
        "mcField20260302203026": {},
        "mcField20260302203214": {},
        "mcField20260302203521": {},
        "mcField20260302203754": {},
        "mcField20260302204008": {},
        "mcField20260302204855": {},
        "name": {},
        "phone": {},
        "state": {},
        "zIP": {}
      },
      "id": "string",
      "ipAddress": {},
      "openRate": 1,
      "opensCount": 1,
      "optedInAt": {},
      "optinIp": {},
      "sent": 1,
      "source": "string",
      "status": "string",
      "subscribedAt": "string",
      "unsubscribedAt": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickRate` | number |  |
| `clicksCount` | number |  |
| `createdAt` | string |  |
| `email` | string |  |
| `fields.city` | object |  |
| `fields.company` | object |  |
| `fields.country` | object |  |
| `fields.lastName` | object |  |
| `fields.mcField20260302202529` | object |  |
| `fields.mcField20260302202809` | object |  |
| `fields.mcField20260302203026` | object |  |
| `fields.mcField20260302203214` | object |  |
| `fields.mcField20260302203521` | object |  |
| `fields.mcField20260302203754` | object |  |
| `fields.mcField20260302204008` | object |  |
| `fields.mcField20260302204855` | object |  |
| `fields.name` | object |  |
| `fields.phone` | object |  |
| `fields.state` | object |  |
| `fields.zIP` | object |  |
| `id` | string |  |
| `ipAddress` | object |  |
| `openRate` | number |  |
| `opensCount` | number |  |
| `optedInAt` | object |  |
| `optinIp` | object |  |
| `sent` | number |  |
| `source` | string |  |
| `status` | string |  |
| `subscribedAt` | string |  |
| `unsubscribedAt` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native MailerLite API, this operation is `GET /subscribers` (base URL `https://connect.mailerlite.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

