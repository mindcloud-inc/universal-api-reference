# Microsoft Power BI: Get Report in Installed App



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-report-in-installed-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-report-in-installed-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-report-in-installed-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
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
| `appId` | string | yes | The installed app ID. |
| `reportId` | string | yes | The report ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "datasetId": "string",
      "description": "string",
      "embedUrl": "https://example.com",
      "format": "string",
      "id": "string",
      "isOwnedByMe": true,
      "name": "Ava Chen",
      "originalReportId": "string",
      "reportType": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string | The app ID when the report belongs to an app. |
| `datasetId` | string | The dataset ID of the report. |
| `description` | string | The report description. |
| `embedUrl` | string | The embed URL of the report. |
| `format` | string | The report definition format type. |
| `id` | string | The report ID. |
| `isOwnedByMe` | boolean | Whether the current user can modify or copy the report. |
| `name` | string | The report name. |
| `originalReportId` | string | The original report ID when published as an app. |
| `reportType` | string | The report type. |
| `webUrl` | string | The web URL of the report. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET apps/[:appId]/reports/[:reportId]` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-in-installed-app.md) for the provider-specific parameters and requirements.

