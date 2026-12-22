# Wufoo: Count Report Entries

Retrieves the entry count for a Wufoo report.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/count-report-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/count-report-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/count-report-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The report hash or identifier whose entries to count. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entryCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entryCount` | number | The number of entries included in the report. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /reports/:identifier/entries/count.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-report-entries.md) for the provider-specific parameters and requirements.

