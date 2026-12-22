# Goodbarber eCommerce: List Variant Options



```
POST https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-variant-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goodbarber eCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-variant-options/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-variant-options/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Restricts the list of returned options to the ones whose name contains the provided argument. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "next": "string",
      "options": [
        {}
      ],
      "previous": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | <div class="field_description">Number of options returned by the API.</div> |
| `next` | string | <div class="field_description">URL to access the next page of the options list.</div> |
| `options` | array<object> | <div class="field_description">List of variant options.</div> |
| `previous` | string | <div class="field_description">URL to access the previous page of the options list.</div> |

## Native endpoint

Through the native Goodbarber eCommerce API, this operation is `GET /publicapi/v2/general/catalog/:webzine_id/option/` (base URL `https://commerce.goodbarber.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-variant-options.md) for the provider-specific parameters and requirements.

