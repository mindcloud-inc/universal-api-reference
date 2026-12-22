# Typeform: List Translation Statuses



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-translation-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-translation-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-translation-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | Typeform form identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "languages": [
        {
          "code": "string",
          "isMain": true,
          "status": "string"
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
| `languages` | array<object> | Language statuses for the form translation set. |
| `languages[].code` | string | Language code. |
| `languages[].isMain` | boolean | Whether this is the form main language. |
| `languages[].status` | string | Translation status for this language. |

## Native endpoint

Through the native Typeform API, this operation is `GET /forms/:formId/translations/status` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-translation-statuses.md) for the provider-specific parameters and requirements.

