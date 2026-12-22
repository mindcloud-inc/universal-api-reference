# Kite Suite: Get Form Theme Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-theme-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-theme-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layout": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-theme-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layout": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layout` | string | yes | Layout type to filter templates |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "isLive": true,
      "layout": "string",
      "previewImage": {},
      "themeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | The template ID |
| `isLive` | boolean | Whether the template is available for use |
| `layout` | string | Layout type of the form |
| `previewImage` | object |  |
| `themeName` | string | Name of the theme |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/form-theme` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-theme-templates.md) for the provider-specific parameters and requirements.

