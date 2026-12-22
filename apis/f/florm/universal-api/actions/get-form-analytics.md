# Florm: Get Form Analytics

Retrieves analytics for a Florm form.

```
POST https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Florm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formGuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formGuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formGuid` | string | yes | GUID of the Florm form to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allSessions": 1,
      "finalSessions": 1,
      "guid": "string",
      "meta": {},
      "name": "Ava Chen",
      "sharedGuid": "string",
      "steps": [
        {}
      ],
      "urlParameters": [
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
| `allSessions` | number | Total session count when present. |
| `finalSessions` | number | Final session count when present. |
| `guid` | string | GUID of the analyzed form. |
| `meta` | object | Analytics metadata object. |
| `name` | string | Form name. |
| `sharedGuid` | string | Shared GUID of the analyzed form. |
| `steps` | array<object> | Per-step analytics. |
| `urlParameters` | array<object> | Analytics grouped by URL parameter. |

## Native endpoint

Through the native Florm API, this operation is `POST /v1/analytics/form/:form_guid` (base URL `https://api.florm.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-analytics.md) for the provider-specific parameters and requirements.

