# imgix: Get Report

Retrieves a report from imgix.

```
POST https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a imgix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `reportId` | string | yes | The imgix report id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "completed": true,
          "files": [
            "string"
          ],
          "periodEnd": 1,
          "periodStart": 1,
          "reportKey": "string",
          "reportType": "string"
        },
        "id": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.attributes.completed` | boolean |  |
| `data.attributes.files[]` | string |  |
| `data.attributes.periodEnd` | number |  |
| `data.attributes.periodStart` | number |  |
| `data.attributes.reportKey` | string |  |
| `data.attributes.reportType` | string |  |
| `data.id` | string |  |
| `data.type` | string |  |

## Native endpoint

Through the native imgix API, this operation is `GET reports/:reportId` (base URL `https://api.imgix.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report.md) for the provider-specific parameters and requirements.

