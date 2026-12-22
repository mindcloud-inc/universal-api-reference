# Smartsheet: List Reports

Retrieves reports from Smartsheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartsheet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modifiedSince` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "pageNumber": 1,
      "pageSize": 1,
      "totalCount": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | object | Report row returned by Smartsheet. |
| `pageNumber` | number | Current page number. |
| `pageSize` | number | Number of reports returned per page. |
| `totalCount` | number | Total number of matching reports. |
| `totalPages` | number | Total number of pages available. |

## Native endpoint

Through the native Smartsheet API, this operation is `GET /reports` (base URL `https://api.smartsheet.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reports.md) for the provider-specific parameters and requirements.

