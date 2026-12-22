# Paperform: Get Form Coupon

Retrieves a coupon from a Paperform form.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slugOrId": "contact-form",
    "code": "SUMMER20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-coupon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slugOrId": "contact-form",
      "code": "SUMMER20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slugOrId` | list<string> | yes | Example: `contact-form`. |
| `code` | string | yes | Example: `SUMMER20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "discountAmount": 1,
      "discountPercentage": 1,
      "enabled": true,
      "formSlugOrId": "string",
      "target": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `discountAmount` | number |  |
| `discountPercentage` | number |  |
| `enabled` | boolean |  |
| `formSlugOrId` | string | Form slug or ID used to build the Paperform editor URL. |
| `target` | string |  |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id/coupons/:code` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-coupon.md) for the provider-specific parameters and requirements.

