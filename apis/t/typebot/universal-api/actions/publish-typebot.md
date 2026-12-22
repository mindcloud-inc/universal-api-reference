# Typebot: Publish Typebot



```
POST https://connect.mindcloud.co/v2/universal/apps/typebot/actions/publish-typebot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typebot/actions/publish-typebot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typebotId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typebot/actions/publish-typebot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typebotId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typebotId` | string | yes | The Typebot ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "warnings": [
        {
          "trademark": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `warnings[].trademark` | string |  |
| `warnings[].type` | string |  |

## Native endpoint

Through the native Typebot API, this operation is `POST /v1/typebots/:typebotId/publish` (base URL `https://app.typebot.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/publish-typebot.md) for the provider-specific parameters and requirements.

