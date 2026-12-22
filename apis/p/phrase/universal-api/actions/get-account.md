# Phrase: Get Account

Retrieves a single account from Phrase.

```
POST https://connect.mindcloud.co/v2/universal/apps/phrase/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phrase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phrase/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phrase/actions/get-account/run', {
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
| `id` | string | no | Phrase account id to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "company_logo_url": "https://example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "roles": [
        "string"
      ],
      "slug": "string",
      "subscription": {},
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `company_logo_url` | string |  |
| `created_at` | date |  |
| `id` | string |  |
| `name` | string |  |
| `roles` | array<string> |  |
| `slug` | string |  |
| `subscription` | object |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Phrase API, this operation is `GET /accounts/{id}` (base URL `https://api.phrase.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

