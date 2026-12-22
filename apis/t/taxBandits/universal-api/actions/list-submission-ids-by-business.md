# TaxBandits: List Submission IDs by Business

Retrieves submission IDs for a business in TaxBandits.

```
POST https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-submission-ids-by-business/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaxBandits `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-submission-ids-by-business/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/list-submission-ids-by-business/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "BusinessId": "string",
      "Errors": [
        {}
      ],
      "PayerRef": "string",
      "StatusCode": 1,
      "StatusMessage": "string",
      "StatusName": "Ava Chen",
      "Submissions": [
        {}
      ],
      "TIN": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BusinessId` | string |  |
| `Errors` | array<object> |  |
| `PayerRef` | string |  |
| `StatusCode` | number |  |
| `StatusMessage` | string |  |
| `StatusName` | string |  |
| `Submissions` | array<object> |  |
| `TIN` | string |  |

## Native endpoint

Through the native TaxBandits API, this operation is `GET Utility/GetSubmissionIdByBusiness` (base URL `https://testapi.taxbandits.com/v1.7.3/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-submission-ids-by-business.md) for the provider-specific parameters and requirements.

