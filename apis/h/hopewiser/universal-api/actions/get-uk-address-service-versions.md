# Hopewiser: Get UK Address Service Versions



```
POST https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-uk-address-service-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hopewiser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-uk-address-service-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "maf": "uk-rm-paf-mr"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-uk-address-service-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "maf": "uk-rm-paf-mr"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `maf` | string | yes | Hopewiser MAF identity. This tenant is provisioned for uk-rm-paf-mr. Default: `uk-rm-paf-mr`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aTLASLIVESERVERVersion": "string",
      "atlasliveversion": "string",
      "aTLASVersion": "string",
      "mAFVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aTLASLIVESERVERVersion` | string | Atlas Live server version. |
| `atlasliveversion` | string | Atlas Live version. |
| `aTLASVersion` | string | Atlas engine version. |
| `mAFVersion` | string | Master Address File version. |

## Native endpoint

Through the native Hopewiser API, this operation is `GET /atlaslive/json/:maf` (base URL `https://cloud.hopewiser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-uk-address-service-versions.md) for the provider-specific parameters and requirements.

