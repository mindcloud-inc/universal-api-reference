# SparkPost: List Tracking Domains



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-tracking-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-tracking-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-tracking-domains/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `default` | boolean | no | Filter to default tracking domains. |
| `subaccounts` | boolean | no | Include tracking domains for subaccounts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "default": true,
      "domain": "string",
      "port": 1,
      "secure": true,
      "status": {},
      "usesManagedCertificate": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default` | boolean |  |
| `domain` | string |  |
| `port` | number |  |
| `secure` | boolean |  |
| `status` | object |  |
| `usesManagedCertificate` | boolean |  |

## Native endpoint

Through the native SparkPost API, this operation is `GET /tracking-domains` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tracking-domains.md) for the provider-specific parameters and requirements.

