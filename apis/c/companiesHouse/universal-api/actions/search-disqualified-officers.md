# Companies House: Search Disqualified Officers

Finds disqualified officers in Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-disqualified-officers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-disqualified-officers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-disqualified-officers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | The search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        "string"
      ],
      "items_per_page": 1,
      "kind": "string",
      "page_number": 1,
      "start_index": 1,
      "total_results": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array |  |
| `items_per_page` | number |  |
| `kind` | string |  |
| `page_number` | number |  |
| `start_index` | number |  |
| `total_results` | number |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /search/disqualified-officers` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-disqualified-officers.md) for the provider-specific parameters and requirements.

