# Quickbase: Run a Report

Runs a Quickbase report and returns its results.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "reportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | yes | The Quickbase table identifier. |
| `reportId` | string | yes | The Quickbase report identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | number | no | The number of rows to skip before returning report results. |
| `top` | number | no | The maximum number of rows to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "fields": [
        {}
      ],
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | The returned report rows. |
| `fields` | array<object> | Metadata for the report fields. |
| `metadata` | object | Result metadata including counts and pagination values. |

## Native endpoint

Through the native Quickbase API, this operation is `POST v1/reports/:reportId/run` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-a-report.md) for the provider-specific parameters and requirements.

