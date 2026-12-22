# Dpd2: Get Storefront

Retrieves a storefront from DPD by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/dpd2/actions/get-storefront/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dpd2 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dpd2/actions/get-storefront/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dpd2/actions/get-storefront/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Unique storefront ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_email": "ava@example.com",
      "contact_name": "Ava Chen",
      "currency": "string",
      "id": 1,
      "name": "Ava Chen",
      "subdomain": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_email` | string | Contact email. |
| `contact_name` | string | Contact name. |
| `currency` | string | Store currency. |
| `id` | number | Unique storefront ID. |
| `name` | string | Storefront name. |
| `subdomain` | string | DPD subdomain for v2 storefronts. |
| `type` | string | Storefront type. |
| `url` | string | Storefront URL when present. |

## Native endpoint

Through the native Dpd2 API, this operation is `GET /storefronts/:id` (base URL `https://api.getdpd.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storefront.md) for the provider-specific parameters and requirements.

