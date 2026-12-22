# Power Assist: Count Substring Instances

Counts substring matches with Power Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/count-substring-instances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Power Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/count-substring-instances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "string": "string",
    "substring": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/count-substring-instances/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "string": "string",
      "substring": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `string` | string | yes | The string to search within. |
| `substring` | string | yes | The substring to count. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ignoreCase` | boolean | no | Whether matching should ignore letter case. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result` | number | Number of substring instances. |

## Native endpoint

Through the native Power Assist API, this operation is `POST /api/string/countInstances` (base URL `https://power-assist.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-substring-instances.md) for the provider-specific parameters and requirements.

