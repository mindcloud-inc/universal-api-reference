# Kiwili: Get Estimate Details

Retrieves details for an estimate in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-estimate-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-estimate-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "estimate_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-estimate-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "estimate_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `estimate_id` | number | yes | The Kiwili estimate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "EnterpriseId": 1,
      "Id": 1,
      "Number": "string",
      "Status": "string",
      "TotalNoTax": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `EnterpriseId` | number |  |
| `Id` | number |  |
| `Number` | string |  |
| `Status` | string |  |
| `TotalNoTax` | number |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /estimate/:estimate_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-estimate-details.md) for the provider-specific parameters and requirements.

