# Maildrip: Update metadata attributes for multiple contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/update-metadata-attributes-for-multiple-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/update-metadata-attributes-for-multiple-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactIds[]": [
      "string"
    ],
    "attributes": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/update-metadata-attributes-for-multiple-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactIds[]": ["string"],
      "attributes": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactIds[]` | array<string> | yes | Array of contact IDs to update (max 100) Accepts multiple values as an array. |
| `attributes` | object | yes | Object with attribute key-value pairs to update (max 10 attributes). Keys must be alphanumeric with underscores/hyphens (max 50 chars). Values must be primitives (max 500 chars). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native Maildrip API, this operation is `PUT /api/v1/contacts/bulk-attributes` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-metadata-attributes-for-multiple-contacts.md) for the provider-specific parameters and requirements.

