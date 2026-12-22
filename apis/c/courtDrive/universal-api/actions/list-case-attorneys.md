# Court Drive: List Case Attorneys



```
POST https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/list-case-attorneys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Court Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/list-case-attorneys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "caseNumber": "string",
    "courtCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/list-case-attorneys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "caseNumber": "string",
      "courtCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `caseNumber` | string | yes | PACER case number for the attorneys list. |
| `courtCode` | string | yes | PACER court code for the attorneys list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attorneys": [
        {}
      ],
      "case": {},
      "links": {},
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attorneys` | array<object> |  |
| `case` | object |  |
| `links` | object |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Court Drive API, this operation is `GET /cases/pacer/{court_code}/{case_number}/attorneys` (base URL `https://v1.courtapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-case-attorneys.md) for the provider-specific parameters and requirements.

