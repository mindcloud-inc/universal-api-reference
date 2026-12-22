# Florm: Export Form Analytics

Creates an export task for Florm form analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/florm/actions/export-form-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Florm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/export-form-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string",
    "formGuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/florm/actions/export-form-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string",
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
| `type` | string | yes | Export file type. |
| `formGuid` | string | yes | GUID of the Florm form to export analytics for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resultString": "string",
      "status": "string",
      "taskGuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resultString` | string | Provider result string when available. |
| `status` | string | Current export task status. |
| `taskGuid` | string | GUID of the created export task. |

## Native endpoint

Through the native Florm API, this operation is `POST /v1/export/form/analytics` (base URL `https://api.florm.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-form-analytics.md) for the provider-specific parameters and requirements.

