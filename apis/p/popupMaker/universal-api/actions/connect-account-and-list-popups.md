# Popup Maker: Connect Account and List Popups

Retrieves connected account details and popups from Popup Maker.

```
POST https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Popup Maker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run', {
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
      "isAuthenticate": true,
      "popups": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isAuthenticate` | boolean | Whether the Popup Maker API key authenticated successfully. |
| `popups` | object | Popup inventory returned by Popup Maker for the connected account. |
| `user` | object | Connected Popup Maker account details. |

## Native endpoint

Through the native Popup Maker API, this operation is `POST app/connect` (base URL `https://popupmaker.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/connect-account-and-list-popups.md) for the provider-specific parameters and requirements.

