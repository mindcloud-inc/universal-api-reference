# iPaymu: Get COD Coverage Area

Check whether a location is covered by iPaymu cash-on-delivery service.

```
POST https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/get-cod-coverage-area/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iPaymu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/get-cod-coverage-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "area": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/get-cod-coverage-area/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "area": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `area` | string | yes | Area search text with at least three characters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cityName": "Ava Chen",
      "districtName": "Ava Chen",
      "id": 1,
      "label": "string",
      "provinceName": "Ava Chen",
      "subdistrictName": "Ava Chen",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cityName` | string |  |
| `districtName` | string |  |
| `id` | number |  |
| `label` | string |  |
| `provinceName` | string |  |
| `subdistrictName` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native iPaymu API, this operation is `GET /cod/area` (base URL `https://my.ipaymu.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cod-coverage-area.md) for the provider-specific parameters and requirements.

