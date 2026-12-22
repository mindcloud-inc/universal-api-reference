# Walmart: Get Taxonomy by Spec

Retrieve a list of all Categories and Sub-categories that are available on Walmart.com for the Item spec version you specify.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-taxonomy-by-spec/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-taxonomy-by-spec/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-taxonomy-by-spec/run', {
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
| `feedType` | list<string> | no | The type of feed specifies the nature of the update. Select an option from the drop-down list based on the type of update you need to perform. Example: MP_WFS_ITEM indicates the new WFS Item set up. Example: `item`. |
| `version` | list<list> | no | Specifies the version for the `feedType` |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": "string",
      "categoryName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | string |  |
| `categoryName` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/utilities/taxonomy` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-taxonomy-by-spec.md) for the provider-specific parameters and requirements.

