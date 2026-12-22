# ActivityInfo: Get Record

Retrieves a record from an ActivityInfo form.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | ActivityInfo form ID. |
| `recordId` | string | yes | ActivityInfo record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": {},
      "formId": "string",
      "lastEditTime": 1,
      "parentRecordId": "string",
      "recordId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields` | object | Record field values keyed by field ID. |
| `formId` | string | Form ID. |
| `lastEditTime` | number | Last edit time. |
| `parentRecordId` | string | Parent record ID, when present. |
| `recordId` | string | Record ID. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/form/:formId/record/:recordId` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record.md) for the provider-specific parameters and requirements.

