# Pappers: Get API Usage



```
POST https://connect.mindcloud.co/v2/universal/apps/pappers/actions/get-api-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pappers `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pappers/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pappers/actions/get-api-usage/run', {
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
      "jetonsAbonnement": 1,
      "jetonsAbonnementUtilises": 1,
      "jetonsPayAsYouGoRestants": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jetonsAbonnement` | number |  |
| `jetonsAbonnementUtilises` | number |  |
| `jetonsPayAsYouGoRestants` | number |  |

## Native endpoint

Through the native Pappers API, this operation is `GET /suivi-jetons` (base URL `https://api.pappers.fr/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-usage.md) for the provider-specific parameters and requirements.

