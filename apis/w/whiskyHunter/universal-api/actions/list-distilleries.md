# Whisky Hunter: List Distilleries

Retrieves distillery details from Whisky Hunter.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/list-distilleries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whisky Hunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/list-distilleries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/list-distilleries/run', {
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
      "country": "string",
      "name": "Ava Chen",
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string | Distillery country. |
| `name` | string | Distillery name. |
| `slug` | string | Distillery slug used by Whisky Hunter. |

## Native endpoint

Through the native Whisky Hunter API, this operation is `GET /distilleries_info/` (base URL `https://whiskyhunter.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-distilleries.md) for the provider-specific parameters and requirements.

