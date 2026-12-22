# Webex Interact: Retrieve account metadata

Retrieves account metadata from Webex Interact.

```
POST https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex Interact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run', {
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
      "account_balance": 1,
      "account_status": "string",
      "account_uid": "string",
      "created": "string",
      "default_currency": "string",
      "home_region": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_balance` | number |  |
| `account_status` | string |  |
| `account_uid` | string |  |
| `created` | string |  |
| `default_currency` | string |  |
| `home_region` | string |  |
| `time_zone` | string |  |

## Native endpoint

Through the native Webex Interact API, this operation is `GET /identity/v1/account` (base URL `https://api.webexinteract.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-account-metadata.md) for the provider-specific parameters and requirements.

