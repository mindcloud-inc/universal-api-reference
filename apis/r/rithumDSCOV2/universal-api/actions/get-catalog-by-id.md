# Rithum DSCO: Get Catalog Object

Retrieves a catalog item from Rithum DSCO.

```
POST https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum DSCO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemKey": "string",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemKey": "string",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemKey` | string | yes | Required identifier key used to find the catalog object. |
| `value` | string | yes | Required identifier value used to find the catalog object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dscoItemId": "string",
      "sku": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dscoItemId` | string | DSCO catalog item ID. |
| `sku` | string | Catalog item SKU. |
| `title` | string | Catalog item title. |

## Native endpoint

Through the native Rithum DSCO API, this operation is `GET catalog` (base URL `https://api.dsco.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog-by-id.md) for the provider-specific parameters and requirements.

