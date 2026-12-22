# Postmark: Get Domain

Retrieves a domain from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | string | yes | The Postmark domain ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DKIMPendingHost": "string",
      "DKIMVerified": true,
      "ID": 1,
      "Name": "Ava Chen",
      "ReturnPathDomain": "string",
      "ReturnPathDomainVerified": true,
      "SPFHost": "string",
      "SPFVerified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DKIMPendingHost` | string |  |
| `DKIMVerified` | boolean |  |
| `ID` | number |  |
| `Name` | string |  |
| `ReturnPathDomain` | string |  |
| `ReturnPathDomainVerified` | boolean |  |
| `SPFHost` | string |  |
| `SPFVerified` | boolean |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /domains/:domainId` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain.md) for the provider-specific parameters and requirements.

