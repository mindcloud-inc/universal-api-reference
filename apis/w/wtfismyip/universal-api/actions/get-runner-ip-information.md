# wtfismyip: Get Runner IP Information



```
POST https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a wtfismyip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information/run', {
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
      "YourFuckingCity": "string",
      "YourFuckingCountry": "string",
      "YourFuckingCountryCode": "string",
      "YourFuckingHostname": "Ava Chen",
      "YourFuckingIPAddress": "string",
      "YourFuckingISP": "string",
      "YourFuckingLocation": "string",
      "YourFuckingTorExit": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `YourFuckingCity` | string | City associated with the observed runner IP. |
| `YourFuckingCountry` | string | Country associated with the observed runner IP. |
| `YourFuckingCountryCode` | string | Country code associated with the observed runner IP. |
| `YourFuckingHostname` | string | Reverse hostname for the observed runner IP. |
| `YourFuckingIPAddress` | string | Public IP address observed by wtfismyip for the MindCloud runner. |
| `YourFuckingISP` | string | ISP associated with the observed runner IP. |
| `YourFuckingLocation` | string | Location associated with the observed runner IP. |
| `YourFuckingTorExit` | boolean | Whether the observed runner IP is a Tor exit node. |

## Native endpoint

Through the native wtfismyip API, this operation is `GET /json` (base URL `https://wtfismyip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-runner-ip-information.md) for the provider-specific parameters and requirements.

