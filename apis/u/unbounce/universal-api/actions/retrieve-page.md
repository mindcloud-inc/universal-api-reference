# Unbounce: Retrieve Page

Retrieves details for an Unbounce page.

```
POST https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unbounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/retrieve-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page_id` | string | yes | Unbounce page ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "domain": "string",
      "id": "string",
      "integrations": [
        {}
      ],
      "integrationsCount": 1,
      "integrationsErrorsCount": 1,
      "lastPublishedAt": "string",
      "metadata": {},
      "name": "Ava Chen",
      "state": "string",
      "subAccountId": "string",
      "tests": {},
      "url": "https://example.com",
      "variantsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `domain` | string |  |
| `id` | string |  |
| `integrations` | array<object> |  |
| `integrationsCount` | number |  |
| `integrationsErrorsCount` | number |  |
| `lastPublishedAt` | string |  |
| `metadata` | object |  |
| `name` | string |  |
| `state` | string |  |
| `subAccountId` | string |  |
| `tests` | object |  |
| `url` | string |  |
| `variantsCount` | number |  |

## Native endpoint

Through the native Unbounce API, this operation is `GET /pages/:page_id` (base URL `https://api.unbounce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-page.md) for the provider-specific parameters and requirements.

