# Bureau of Economic Analysis: Get Parameter Values

Retrieves parameter values for a Bureau of Economic Analysis dataset.

```
POST https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-parameter-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bureau of Economic Analysis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-parameter-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset_name": "Ava Chen",
    "parameter_name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-parameter-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset_name": "Ava Chen",
      "parameter_name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset_name` | string | yes | BEA dataset name, such as NIPA, Regional, or GDPbyIndustry. |
| `parameter_name` | string | yes | Parameter whose valid values should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BEAAPI": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BEAAPI` | object | BEA API response envelope containing Request and Results. |

## Native endpoint

Through the native Bureau of Economic Analysis API, this operation is `GET /data` (base URL `https://apps.bea.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-parameter-values.md) for the provider-specific parameters and requirements.

