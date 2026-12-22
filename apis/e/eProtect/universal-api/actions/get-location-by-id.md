# 3E Protect: Get Location by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/get-location-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 3E Protect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/get-location-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/get-location-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | string | yes | Location ID returned by List Locations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "locationUID": "string",
      "locationName": "Ava Chen",
      "locationID": 1,
      "deactivated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `locationUID` | string |  |
| `locationName` | string |  |
| `locationID` | number |  |
| `deactivated` | boolean |  |

## Native endpoint

Through the native 3E Protect API, this operation is `GET /location/id/:locationId` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-by-id.md) for the provider-specific parameters and requirements.

