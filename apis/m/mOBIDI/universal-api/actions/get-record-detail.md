# MOBIDI: Get Record Detail

Retrieves detailed record data from MOBIDI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/get-record-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOBIDI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/get-record-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/get-record-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | MOBIDI record identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AlternateId": "string",
      "annotations": [
        {}
      ],
      "attachments": [
        {}
      ],
      "attributes": [
        {}
      ],
      "Info": "string",
      "IsReadonlyRecord": true,
      "points": {},
      "record": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AlternateId` | string | Optional alternate record identifier. |
| `annotations` | array<object> | Annotations for the record. |
| `attachments` | array<object> | Attachment list for the record. |
| `attributes` | array<object> | Attribute list for the record. |
| `Info` | string | Optional provider info message. |
| `IsReadonlyRecord` | boolean | Whether the returned record is read-only. |
| `points` | object | Optional point/geospatial payload. |
| `record` | object | Core MOBIDI record payload. |

## Native endpoint

Through the native MOBIDI API, this operation is `POST /MobidiQueryManagerHandler` (base URL `https://servis2.dece.com.tr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record-detail.md) for the provider-specific parameters and requirements.

