# UProc: Get Advanced Speech by Text



```
POST https://connect.mindcloud.co/v2/universal/apps/uProc/actions/get-advanced-speech-by-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UProc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uProc/actions/get-advanced-speech-by-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gender": "male",
    "language": "american",
    "text": "Hi! My name is Miquel. I will read any text you type here."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uProc/actions/get-advanced-speech-by-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gender": "male",
      "language": "american",
      "text": "Hi! My name is Miquel. I will read any text you type here."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gender` | string | yes | Voice gender. Default: `male`. |
| `language` | string | yes | Voice language or accent. Default: `american`. |
| `text` | string | yes | Text to convert into speech. Default: `Hi! My name is Miquel. I will read any text you type here.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "criteria": "string",
      "error": true,
      "message": {},
      "normalized": true,
      "params": {},
      "price": 1,
      "processor": "string",
      "realPrice": 1,
      "result": true,
      "time": 1,
      "totalRows": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | Remaining account balance when returned. |
| `criteria` | string | Applied matching criteria when returned. |
| `error` | boolean | Provider error flag when returned. |
| `message` | object | Processor response payload. |
| `normalized` | boolean | Normalization flag when returned. |
| `params` | object | Normalized processor input parameters. |
| `price` | number | Request price when returned. |
| `processor` | string | Executed uProc processor key. |
| `realPrice` | number | Effective request price when returned. |
| `result` | boolean | Processor result flag. |
| `time` | number | Execution time when returned. |
| `totalRows` | number | Total processed rows when returned. |

## Native endpoint

Through the native UProc API, this operation is `POST /process` (base URL `https://api.uproc.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-advanced-speech-by-text.md) for the provider-specific parameters and requirements.

