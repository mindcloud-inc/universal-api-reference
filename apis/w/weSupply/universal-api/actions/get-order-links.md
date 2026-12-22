# WeSupply: Get Order Links

Retrieves WeSupply order links for external order IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-order-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-order-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-order-links/run', {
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
| `orderExternalOrderIds` | string | no | Comma-separated external order IDs to convert into direct WeSupply order links. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId1": "string",
      "externalId2": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId1` | string | Example direct order link returned by WeSupply. |
| `externalId2` | string | Additional direct order link returned by WeSupply when multiple external order IDs are requested. |

## Native endpoint

Through the native WeSupply API, this operation is `GET /authLinks` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-links.md) for the provider-specific parameters and requirements.

