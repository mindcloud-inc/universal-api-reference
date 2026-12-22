# Constant Contact: Get Contact Consent Counts

Retrieves contact consent counts from Constant Contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/get-contact-consent-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Constant Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/get-contact-consent-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/get-contact-consent-counts/run', {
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
| `include` | string | no | Include optional count detail (for example `new_subscriber`). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "explicit": 1,
      "implicit": 1,
      "pending": 1,
      "total": 1,
      "unsubscribed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `explicit` | number |  |
| `implicit` | number |  |
| `pending` | number |  |
| `total` | number |  |
| `unsubscribed` | number |  |

## Native endpoint

Through the native Constant Contact API, this operation is `GET /contacts/counts` (base URL `https://api.cc.email/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-consent-counts.md) for the provider-specific parameters and requirements.

