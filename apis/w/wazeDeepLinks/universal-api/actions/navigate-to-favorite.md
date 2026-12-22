# Waze Deep Links: Navigate To Favorite

Generates a Waze navigation URL to a saved favorite.

```
POST https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/navigate-to-favorite/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Waze Deep Links `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/navigate-to-favorite/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "favorite": "Home"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/navigate-to-favorite/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "favorite": "Home"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `favorite` | list | yes | Saved Waze favorite destination. One of: `Home`, `Work`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | Generated Waze deep link URL. |

## Native endpoint

Through the native Waze Deep Links API, this operation is `GET https://waze.com/ul` (base URL `https://waze.com/ul`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/navigate-to-favorite.md) for the provider-specific parameters and requirements.

