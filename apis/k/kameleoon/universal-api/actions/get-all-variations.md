# Kameleoon: Get all variations



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-variations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-variations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-variations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paramsIo": "page=1, perPage=20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paramsIo` | string | yes | Required query object documented by Kameleoon for list endpoints. Example: `page=1, perPage=20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": 1,
      "cssCode": "string",
      "customJson": "string",
      "experimentId": 1,
      "forceNoFlicker": true,
      "id": 1,
      "isJsCodeAfterDomReady": true,
      "jsCode": "string",
      "name": "Ava Chen",
      "personalizationId": 1,
      "prompt": {},
      "promptSource": "string",
      "redirection": {},
      "shadowDom": true,
      "siteId": 1,
      "textInput": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | number |  |
| `cssCode` | string |  |
| `customJson` | string |  |
| `experimentId` | number |  |
| `forceNoFlicker` | boolean |  |
| `id` | number |  |
| `isJsCodeAfterDomReady` | boolean |  |
| `jsCode` | string |  |
| `name` | string |  |
| `personalizationId` | number |  |
| `prompt` | object |  |
| `promptSource` | string |  |
| `redirection` | object |  |
| `shadowDom` | boolean |  |
| `siteId` | number |  |
| `textInput` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET variations` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-variations.md) for the provider-specific parameters and requirements.

