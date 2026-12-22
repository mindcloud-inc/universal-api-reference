# Zoho People: List Form Records

Retrieves records from a Zoho People form.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/list-form-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/list-form-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/list-form-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formLinkName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formLinkName` | string | yes | Zoho People formLinkName. Example: employee. |
| `slIndex` | number | no | Record index to start fetching from. Zoho record indexes start at 1. Default: `1`. |
| `limit` | number | no | Maximum number of records to fetch in this request. Zoho documents a maximum of 200. Default: `200`. |
| `searchColumn` | string | no | Optional employee column to search, such as EMPLOYEEID or EMPLOYEEMAILALIAS. |
| `searchValue` | string | no | Value to match for the selected search column. |
| `modifiedTime` | number | no | Fetch only records added or modified after this Unix timestamp in milliseconds. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zoho People API returns.

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/forms/:formLinkName/getRecords` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-records.md) for the provider-specific parameters and requirements.

