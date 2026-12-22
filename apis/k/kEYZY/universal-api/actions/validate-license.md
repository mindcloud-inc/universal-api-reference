# KEYZY: Validate License

Validates a software license in KEYZY.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/validate-license/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/validate-license/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string",
    "serial": "string",
    "version": "2.0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/validate-license/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string",
      "serial": "string",
      "version": "2.0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | A product code. |
| `deviceTag` | string | no | An operating system and bits information string. |
| `hostId` | string | no | An id to recognize the device. |
| `serial` | string | yes | A license serial number to validate. |
| `version` | string | yes | Constant value required by KEYZY. Use 2.0. Default: `2.0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "licenseeEmail": "ava@example.com",
        "licenseeName": "Ava Chen",
        "message": "string",
        "productCode": "string",
        "skuNumber": "string",
        "versionCode": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.licenseeEmail` | string | Licensee email. |
| `data.licenseeName` | string | Licensee name. |
| `data.message` | string | Validation status message. |
| `data.productCode` | string | Validated product code. |
| `data.skuNumber` | string | Validated SKU number. |
| `data.versionCode` | string | Validated version code. |

## Native endpoint

Through the native KEYZY API, this operation is `POST /licenses/valid` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-license.md) for the provider-specific parameters and requirements.

