# Paperform: List Form Webhooks

Retrieves webhooks from a Paperform form.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slugOrId": "contact-form"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slugOrId": "contact-form"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTimezone": "string",
      "createdAt": "string",
      "createdAtUtc": "string",
      "formSlugOrId": "string",
      "id": 1,
      "targetUrl": "https://example.com",
      "triggers": [
        "string"
      ],
      "updatedAt": "string",
      "updatedAtUtc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTimezone` | string |  |
| `createdAt` | string |  |
| `createdAtUtc` | string |  |
| `formSlugOrId` | string | Form slug or ID used to build the Paperform editor URL. |
| `id` | number |  |
| `targetUrl` | string |  |
| `triggers` | array<string> |  |
| `updatedAt` | string |  |
| `updatedAtUtc` | string |  |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id/webhooks` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-webhooks.md) for the provider-specific parameters and requirements.

