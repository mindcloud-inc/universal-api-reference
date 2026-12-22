# Court Drive: Get PACER Region



```
POST https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/get-pacer-region/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Court Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/get-pacer-region/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "regionCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/get-pacer-region/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "regionCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `regionCode` | string | yes | PACER region code to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "links": {},
      "name": "Ava Chen",
      "parent_code": "string",
      "parent_regions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `links` | object |  |
| `name` | string |  |
| `parent_code` | string |  |
| `parent_regions` | array<object> |  |

## Native endpoint

Through the native Court Drive API, this operation is `GET /regions/pacer/{region_code}` (base URL `https://v1.courtapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pacer-region.md) for the provider-specific parameters and requirements.

