# Bookvault: List Sizes

Retrieves available book sizes from Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-sizes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-sizes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-sizes/run', {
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
      "FixedSizing": true,
      "SizeHeight": 1,
      "SizeID": 1,
      "SizeName": "Ava Chen",
      "SizeWidth": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `FixedSizing` | boolean |  |
| `SizeHeight` | number |  |
| `SizeID` | number |  |
| `SizeName` | string |  |
| `SizeWidth` | number |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Sizing` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sizes.md) for the provider-specific parameters and requirements.

