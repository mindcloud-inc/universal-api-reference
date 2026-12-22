# TaxBandits: List W-9s

Retrieves W-9 records from TaxBandits.

```
POST https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-w9s/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaxBandits `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-w9s/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-w9s/run', {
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
| `businessId` | string | no | Business identifier. |
| `page` | string | no | Page number. |
| `pageSize` | string | no | Records per page. |
| `tin` | string | no | Business EIN or SSN. |
| `w9Status` | string | no | Filter by W-9 status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        {}
      ],
      "FormW9Records": [
        {}
      ],
      "Page": 1,
      "PageSize": 1,
      "TotalPages": 1,
      "TotalRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Errors` | array<object> |  |
| `FormW9Records` | array<object> |  |
| `Page` | number |  |
| `PageSize` | number |  |
| `TotalPages` | number |  |
| `TotalRecords` | number |  |

## Native endpoint

Through the native TaxBandits API, this operation is `GET FormW9/List` (base URL `https://testapi.taxbandits.com/v1.7.3/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-w9s.md) for the provider-specific parameters and requirements.

