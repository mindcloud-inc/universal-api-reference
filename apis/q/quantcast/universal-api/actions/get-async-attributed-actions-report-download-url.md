# Quantcast: Get Async Attributed Actions Report Download URL

Retrieves an async attributed actions report download URL from Quantcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-async-attributed-actions-report-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-async-attributed-actions-report-download-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity": "{type:ACCOUNT,id:9974296}",
    "reportRequestId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-async-attributed-actions-report-download-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entity": "{type:ACCOUNT,id:9974296}",
      "reportRequestId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entity` | string | yes | GraphQL EntityInput literal, for example {type: ACCOUNT, id: 123}. Default: `{type:ACCOUNT,id:9974296}`. |
| `reportRequestId` | number | yes | Async report request ID returned by Quantcast. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asyncAttributedActionsReportDownloadURL": {
        "downloadUrl": "https://example.com",
        "reportRequestId": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asyncAttributedActionsReportDownloadURL` | object | Download information for an async attributed actions report. |
| `asyncAttributedActionsReportDownloadURL.downloadUrl` | string | Signed download URL for the generated report. |
| `asyncAttributedActionsReportDownloadURL.reportRequestId` | number | Async attributed actions report identifier. |

## Native endpoint

Through the native Quantcast API, this operation is `GET /api/v2/graphql` (base URL `https://developers.quantcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-async-attributed-actions-report-download-url.md) for the provider-specific parameters and requirements.

