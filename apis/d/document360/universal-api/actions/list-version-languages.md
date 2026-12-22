# Document360: List Version Languages



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-version-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-version-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectVersionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-version-languages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectVersionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectVersionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countryFlagCode": "string",
      "isSetAsDefault": true,
      "languageCode": "string",
      "languageId": "string",
      "languageName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryFlagCode` | string |  |
| `isSetAsDefault` | boolean |  |
| `languageCode` | string |  |
| `languageId` | string |  |
| `languageName` | string |  |

## Native endpoint

Through the native Document360 API, this operation is `GET /v2/Language/:projectVersionId` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-version-languages.md) for the provider-specific parameters and requirements.

