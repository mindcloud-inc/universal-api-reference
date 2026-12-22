# VdoCipher: Update Policy

Updates an existing policy in VdoCipher.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/update-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/update-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/update-policy/run', {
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
| `domainWhitelistMode` | string | no |  |
| `domainWhitelistOverride` | string | no |  |
| `domainWhitelistValues` | string | no |  |
| `geoEffect` | string | no |  |
| `geoList` | string | no |  |
| `id` | string | no |  |
| `name` | string | no |  |
| `rentalDuration` | string | no |  |
| `ttl` | string | no |  |
| `watermarkTemplate` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native VdoCipher API, this operation is `PUT /policy/:id` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-policy.md) for the provider-specific parameters and requirements.

