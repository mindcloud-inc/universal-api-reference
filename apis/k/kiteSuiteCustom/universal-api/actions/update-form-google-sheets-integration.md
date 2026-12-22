# Kite Suite: Update Form Google Sheets Integration



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-sheets-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-sheets-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {},
    "id": "string",
    "selectedAdvancedOptions[]": [
      "string"
    ],
    "selectedFields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-sheets-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {},
      "id": "string",
      "selectedAdvancedOptions[]": ["string"],
      "selectedFields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | yes | Request body |
| `id` | string | yes | ID of the Google Sheets integration to update. |
| `selectedAdvancedOptions[]` | array | yes | Updated array of advanced options to include. |
| `selectedFields[]` | array | yes | Updated array of form element IDs to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object | Updated form integration object. |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/form/integration/google-sheet/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form-google-sheets-integration.md) for the provider-specific parameters and requirements.

