# Tidio: Create Lyro QA Data Source [Plus plan]

Creates a Lyro QA data source in Tidio.

```
POST https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-lyro-qa-data-source-plus-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tidio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-lyro-qa-data-source-plus-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-lyro-qa-data-source-plus-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Question or title for the QA data source item. |
| `content` | string | yes | Plain-text Q&A source content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string |  |

## Native endpoint

Through the native Tidio API, this operation is `POST /lyro/data-sources/qa` (base URL `https://api.tidio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-lyro-qa-data-source-plus-plan.md) for the provider-specific parameters and requirements.

