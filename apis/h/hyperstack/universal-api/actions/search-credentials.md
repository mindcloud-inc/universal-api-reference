# Hyperstack Certificates: Search Credentials



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperstack Certificates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": "1",
    "page_size": "50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-credentials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": "1",
      "page_size": "50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | no | Search term matched against credentials. |
| `page` | number | yes | The page number for pagination. Default: `1`. |
| `page_size` | number | yes | The number of credentials to return per page. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentId": "string",
      "documentUrl": "https://example.com",
      "group": {},
      "issuedOn": "string",
      "metadata": {},
      "privacy": "string",
      "recipient": {},
      "status": "string",
      "validUntil": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentId` | string | Credential document identifier. |
| `documentUrl` | string | Public URL for the credential. |
| `group` | object | Credential group summary. |
| `issuedOn` | string | ISO timestamp when the credential was issued. |
| `metadata` | object | Additional credential metadata. |
| `privacy` | string | Credential visibility mode. |
| `recipient` | object | Recipient identity for the credential. |
| `status` | string | Credential lifecycle status. |
| `validUntil` | string | ISO timestamp when the credential expires, if any. |

## Native endpoint

Through the native Hyperstack Certificates API, this operation is `POST /credentials/search` (base URL `https://api.thehyperstack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-credentials.md) for the provider-specific parameters and requirements.

