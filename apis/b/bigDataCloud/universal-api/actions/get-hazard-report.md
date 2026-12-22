# BigDataCloud: Get Hazard Report

Retrieves hazard report details from BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-hazard-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-hazard-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-hazard-report/run', {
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
| `ip` | string | no | If omitted, BigDataCloud uses the caller IP address. Example: `44.221.74.44`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hostingLikelihood": 1,
      "iCloudPrivateRelay": true,
      "isBlacklistedBlocklistDe": true,
      "isBlacklistedUceprotect": true,
      "isBogon": true,
      "isCellular": true,
      "isHostingAsn": true,
      "isKnownAsMailServer": true,
      "isKnownAsProxy": true,
      "isKnownAsPublicRouter": true,
      "isKnownAsTorServer": true,
      "isKnownAsVpn": true,
      "isSpamhausAsnDrop": true,
      "isSpamhausDrop": true,
      "isSpamhausEdrop": true,
      "isUnreachable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hostingLikelihood` | number |  |
| `iCloudPrivateRelay` | boolean |  |
| `isBlacklistedBlocklistDe` | boolean |  |
| `isBlacklistedUceprotect` | boolean |  |
| `isBogon` | boolean |  |
| `isCellular` | boolean |  |
| `isHostingAsn` | boolean |  |
| `isKnownAsMailServer` | boolean |  |
| `isKnownAsProxy` | boolean |  |
| `isKnownAsPublicRouter` | boolean |  |
| `isKnownAsTorServer` | boolean |  |
| `isKnownAsVpn` | boolean |  |
| `isSpamhausAsnDrop` | boolean |  |
| `isSpamhausDrop` | boolean |  |
| `isSpamhausEdrop` | boolean |  |
| `isUnreachable` | boolean |  |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/hazard-report` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hazard-report.md) for the provider-specific parameters and requirements.

