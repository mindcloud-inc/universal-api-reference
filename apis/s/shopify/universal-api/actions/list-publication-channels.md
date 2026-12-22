# Shopify: List Publication Channels

Retrieves publication channels from Shopify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopify/actions/list-publication-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopify/actions/list-publication-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopify/actions/list-publication-channels/run', {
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
| `variables` | object | no | Container for Shopify GraphQL variables used by this action. |
| `variables.catalogType` | list | no | Optional Shopify catalog type filter. One of: `APP`, `COMPANY_LOCATION`, `MARKET`. |
| `variables.first` | number | no | Max publication channels to return in a single call. Default: `20`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.after` | string | no | Optional cursor for manually fetching the next page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoPublish": true,
      "hasNextCursor": true,
      "id": "string",
      "name": "Ava Chen",
      "nextCursor": "string",
      "supportsFuturePublishing": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoPublish` | boolean | Whether new products auto-publish to this publication. |
| `hasNextCursor` | boolean | Whether another page is available. |
| `id` | string | Shopify publication channel GID. |
| `name` | string | Publication channel name. |
| `nextCursor` | string | Cursor to pass into After Cursor for the next page. |
| `supportsFuturePublishing` | boolean | Whether this publication supports future publishing dates. |

## Native endpoint

Through the native Shopify API, this operation is `POST 2026-01/graphql.json` (base URL `https://{{credentials.storeName}}.myshopify.com/admin/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-publication-channels.md) for the provider-specific parameters and requirements.

