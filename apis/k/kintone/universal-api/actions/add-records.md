# Kintone: Add Records

Creates records in Kintone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kintone/actions/add-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kintone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/add-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": 1,
    "records": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kintone/actions/add-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": 1,
      "records": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | number | yes | The Kintone app ID. |
| `records` | list<object> | yes | An array of record payloads keyed by Kintone field code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ids": [
        "string"
      ],
      "revisions": [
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
| `ids` | array<string> | The created record IDs. |
| `revisions` | array<string> | The new revision numbers for the created records. |

## Native endpoint

Through the native Kintone API, this operation is `POST /records.json` (base URL `{{credentials.baseUrl}}/k/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-records.md) for the provider-specific parameters and requirements.

