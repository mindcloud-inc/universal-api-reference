# Tabidoo: Get App

Retrieves an application from a Tabidoo workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tabidoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | The Tabidoo application ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "internalName": "Ava Chen",
      "isMultiLanguage": true,
      "modules": [
        [
          {}
        ]
      ],
      "name": "Ava Chen",
      "namesI18n": {
        "en": "Ava Chen"
      },
      "tables": [
        [
          "string"
        ]
      ],
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `internalName` | string |  |
| `isMultiLanguage` | boolean |  |
| `modules[]` | array<object> |  |
| `modules[].header` | string |  |
| `modules[].shortId` | string |  |
| `modules[].tableIds[]` | array<string> |  |
| `name` | string |  |
| `namesI18n` | object |  |
| `namesI18n.en` | string |  |
| `tables[]` | array |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Tabidoo API, this operation is `GET /apps/:appId` (base URL `https://app.tabidoo.cloud/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app.md) for the provider-specific parameters and requirements.

