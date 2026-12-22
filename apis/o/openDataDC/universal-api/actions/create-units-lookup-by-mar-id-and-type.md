# Open Data DC: Create Units Lookup By MAR ID And Type



```
POST https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-units-lookup-by-mar-id-and-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Data DC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-units-lookup-by-mar-id-and-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "marid": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-units-lookup-by-mar-id-and-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "marid": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `marid` | string | yes | MAR identifier. |
| `type` | string | yes | Unit type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "0": {
        "FullAddress": "string",
        "MarId": "string",
        "UnitNum": "string",
        "UnitType": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `0` | object | Unit result. |
| `0.FullAddress` | string | Full address. |
| `0.MarId` | string | MAR identifier. |
| `0.UnitNum` | string | Unit number. |
| `0.UnitType` | string | Unit type. |

## Native endpoint

Through the native Open Data DC API, this operation is `POST /api/v2.2/units/:marid/:type` (base URL `https://datagate.dc.gov/mar/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-units-lookup-by-mar-id-and-type.md) for the provider-specific parameters and requirements.

