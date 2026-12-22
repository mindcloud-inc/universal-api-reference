# Mixpanel: Query Saved Insights Report

Retrieves a saved insights report from Mixpanel.

```
POST https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-saved-insights-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mixpanel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-saved-insights-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookmarkId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-saved-insights-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookmarkId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookmarkId` | number | yes | Saved Insights report ID from the Mixpanel URL. Example: `12345`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | no | Required when authenticating with a Mixpanel service account. Example: `12345`. |
| `workspaceId` | number | no | Optional Mixpanel workspace ID. Example: `98765`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "computedAt": "string",
      "dateRange": {
        "fromDate": "string",
        "toDate": "string"
      },
      "headers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `computedAt` | string | Timestamp when Mixpanel computed the report. |
| `dateRange.fromDate` | string | Report start date. |
| `dateRange.toDate` | string | Report end date. |
| `headers[]` | string | Series labels returned by Mixpanel. |

## Native endpoint

Through the native Mixpanel API, this operation is `GET /query/insights` (base URL `https://mixpanel.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-saved-insights-report.md) for the provider-specific parameters and requirements.

