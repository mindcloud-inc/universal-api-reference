# Prospeo: Bulk Enrich Persons

Retrieves enriched person data from Prospeo in bulk.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {
        "full_name": "Satya Nadella",
        "identifier": "satya-nadella",
        "company_website": "microsoft.com"
      }
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data[]": [{"full_name":"Satya Nadella","identifier":"satya-nadella","company_website":"microsoft.com"}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[]` | array<object> | yes | Person records to enrich, up to 50 at once. Default: `[{"full_name":"Satya Nadella","identifier":"satya-nadella","company_website":"microsoft.com"}]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `onlyVerifiedEmail` | boolean | no | Only return records with a verified email. Default: `false`. |
| `enrichMobile` | boolean | no | Enrich mobile phone data when available. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "invalidDatapoints": [
        {}
      ],
      "matched": [
        {}
      ],
      "notMatched": [
        {}
      ],
      "totalCost": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invalidDatapoints` | array<object> |  |
| `matched` | array<object> |  |
| `notMatched` | array<object> |  |
| `totalCost` | number |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /bulk-enrich-person` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-enrich-persons.md) for the provider-specific parameters and requirements.

