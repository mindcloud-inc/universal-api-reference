# CommercioNetwork: Verify Credentials

Retrieves credential verification details from CommercioNetwork.

```
POST https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/verify-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CommercioNetwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "did:com:..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/verify-credentials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "did:com:..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | The Commercio DID or wallet address to inspect for eKYC status. Example: `did:com:...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credentials": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credentials` | array<object> | The eKYC credential statuses available for the wallet address. |

## Native endpoint

Through the native CommercioNetwork API, this operation is `GET /eKYC/:address` (base URL `https://dev-api.commercio.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-credentials.md) for the provider-specific parameters and requirements.

