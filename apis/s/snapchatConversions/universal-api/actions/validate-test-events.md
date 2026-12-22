# Snapchat Conversions: Validate Test Events

Validates test conversion events in Snapchat Conversions.

```
POST https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/validate-test-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snapchat Conversions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/validate-test-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetId": "string",
    "data[]": [
      {}
    ],
    "data[].eventName": "Ava Chen",
    "data[].eventTime": 1,
    "data[].actionSource": "string",
    "data[].eventSourceUrl": "https://example.com",
    "data[].userData": {},
    "data[].userData.em[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/validate-test-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetId": "string",
      "data[]": [{}],
      "data[].eventName": "Ava Chen",
      "data[].eventTime": 1,
      "data[].actionSource": "string",
      "data[].eventSourceUrl": "https://example.com",
      "data[].userData": {},
      "data[].userData.em[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetId` | string | yes | Valid Snapchat Pixel ID or Snap App ID associated with the token. |
| `data[]` | array<object> | yes | Array of test conversion events to validate. |
| `data[].eventName` | string | yes | Snap conversion event name to validate. |
| `data[].eventTime` | number | yes | Epoch timestamp for the event, within the past seven days. |
| `data[].actionSource` | string | yes | Where the event took place. |
| `data[].eventSourceUrl` | string | yes | URL where the web event occurred. |
| `data[].userData` | object | yes | User matching fields for the event. |
| `data[].userData.em[]` | array<string> | yes | SHA-256 normalized email hashes for matching. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Snapchat Conversions API returns.

## Native endpoint

Through the native Snapchat Conversions API, this operation is `POST https://tr.snapchat.com/v3/:asset_id/events/validate` (base URL `https://adsapi.snapchat.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-test-events.md) for the provider-specific parameters and requirements.

