# Statistics Netherlands CBS: Get OData V4 Catalog

Retrieves an OData V4 catalog from Statistics Netherlands CBS.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-catalog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-catalog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-catalog/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | CBS OData v4 catalog identifier, such as CBS. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Authority": "string",
      "ContactPoint": "string",
      "Description": "string",
      "Homepage": "string",
      "Identifier": "string",
      "Index": 1,
      "Language": "string",
      "License": "string",
      "Publisher": "string",
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Authority` | string | Authority URL. |
| `ContactPoint` | string | Contact email. |
| `Description` | string | Catalog description. |
| `Homepage` | string | Catalog homepage. |
| `Identifier` | string | Catalog identifier. |
| `Index` | number | Catalog ordering index. |
| `Language` | string | Catalog language. |
| `License` | string | License URL. |
| `Publisher` | string | Publisher URL. |
| `Title` | string | Catalog title. |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET https://datasets.cbs.nl/odata/v1/CBS/Catalogs('{{identifier}}')` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-o-data-v4-catalog.md) for the provider-specific parameters and requirements.

