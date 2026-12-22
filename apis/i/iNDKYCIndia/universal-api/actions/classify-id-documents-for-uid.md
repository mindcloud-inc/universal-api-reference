# IN-D KYC India: Classify ID Documents For UID

Retrieves ID document classifications in IN-D KYC India by UID.

```
POST https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/classify-id-documents-for-uid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IN-D KYC India `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/classify-id-documents-for-uid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "test-uid",
    "filename": "sample.png",
    "payload": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+/p9sAAAAASUVORK5CYII="
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/classify-id-documents-for-uid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "test-uid",
      "filename": "sample.png",
      "payload": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+/p9sAAAAASUVORK5CYII="
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | UID returned by Generate UID. Default: `test-uid`. |
| `filename` | string | yes | Image file name for the ID document. Default: `sample.png`. |
| `payload` | string | yes | Base64-encoded image content for the ID document. Default: `iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+/p9sAAAAASUVORK5CYII=`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "desc": "string",
      "result": [
        {}
      ],
      "status": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `desc` | string | Description returned by IN-D. |
| `result` | array<object> | Classified document results. |
| `status` | string | Request status. |
| `uid` | string | UID assigned to the KYC process. |

## Native endpoint

Through the native IN-D KYC India API, this operation is `POST /api/class/{uid}` (base URL `https://api.kyc.in-d.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/classify-id-documents-for-uid.md) for the provider-specific parameters and requirements.

