# Webshipper: List Return Portals

Retrieves return portals from Webshipper.

```
POST https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/list-return-portals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webshipper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/list-return-portals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/list-return-portals/run', {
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
| `filter.id` | string | no | Filter by id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowed_days_since_dispatch": "string",
      "custom_style": "string",
      "email_address_resource_options": [
        "ava@example.com"
      ],
      "email_address_source": "ava@example.com",
      "finished_stripe_setup": "string",
      "force_single_page": true,
      "id": "string",
      "locale": "string",
      "mail_templateId": "string",
      "name": "Ava Chen",
      "new_confirmation_mail_template": "string",
      "new_mail_template": "string",
      "optional_return_cause": true,
      "order_channel_id": 1,
      "order_channel_logo": "string",
      "send_immediately": true,
      "shipping_methods": [
        {}
      ],
      "static_notice_email": "ava@example.com",
      "translations": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowed_days_since_dispatch` | string |  |
| `custom_style` | string |  |
| `email_address_resource_options` | array<string> |  |
| `email_address_source` | string |  |
| `finished_stripe_setup` | string |  |
| `force_single_page` | boolean |  |
| `id` | string |  |
| `locale` | string |  |
| `mail_templateId` | string |  |
| `name` | string |  |
| `new_confirmation_mail_template` | string |  |
| `new_mail_template` | string |  |
| `optional_return_cause` | boolean |  |
| `order_channel_id` | number |  |
| `order_channel_logo` | string |  |
| `send_immediately` | boolean |  |
| `shipping_methods` | array<object> |  |
| `static_notice_email` | string |  |
| `translations` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Webshipper API, this operation is `GET /return_portals` (base URL `https://{{credentials.accountName}}.api.webshipper.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-return-portals.md) for the provider-specific parameters and requirements.

