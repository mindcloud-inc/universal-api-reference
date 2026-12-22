# MoreApp: Create Form Version

Creates a form version in MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/create-form-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/create-form-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "formId": "string",
    "id": "string",
    "bodyFields[]": [
      {}
    ],
    "bodyVariables[]": [
      {}
    ],
    "bodyRules[]": [
      {}
    ],
    "bodyTriggers[]": [
      {}
    ],
    "bodyIntegrations[]": [
      {}
    ],
    "settings.interaction": "string",
    "bodyDependencies[]": [
      {}
    ],
    "settings.saveMode": "string",
    "fieldProperties": {},
    "settings.icon": "string",
    "theme.id": "string",
    "settings.searchSettings.enabled": true,
    "settings.searchSettings.fields": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/create-form-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "formId": "string",
      "id": "string",
      "bodyFields[]": [{}],
      "bodyVariables[]": [{}],
      "bodyRules[]": [{}],
      "bodyTriggers[]": [{}],
      "bodyIntegrations[]": [{}],
      "settings.interaction": "string",
      "bodyDependencies[]": [{}],
      "settings.saveMode": "string",
      "fieldProperties": {},
      "settings.icon": "string",
      "theme.id": "string",
      "settings.searchSettings.enabled": true,
      "settings.searchSettings.fields": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes |  |
| `formId` | string | yes |  |
| `brandingId` | string | no |  |
| `id` | string | yes |  |
| `bodyFields[]` | array<object> | yes |  |
| `bodyVariables[]` | array<object> | yes | Variables array for the form version. |
| `bodyRules[]` | array<object> | yes |  |
| `bodyTriggers[]` | array<object> | yes |  |
| `bodyIntegrations[]` | array<object> | yes |  |
| `settings.interaction` | string | yes |  |
| `bodyDependencies[]` | array<object> | yes | Dependencies array for the form version. |
| `settings.saveMode` | string | yes |  |
| `fieldProperties` | object | yes | Field properties map for the form version. |
| `settings.icon` | string | yes |  |
| `theme.id` | string | yes |  |
| `settings.searchSettings.enabled` | boolean | yes |  |
| `settings.searchSettings.fields` | object | yes |  |
| `bodyFormId` | string | no | Form ID in the request body. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dependencies": [
        {}
      ],
      "fieldProperties": {},
      "fields": [
        {}
      ],
      "formId": "string",
      "id": "string",
      "integrations": [
        {}
      ],
      "meta": {},
      "rules": [
        {}
      ],
      "settings": {},
      "theme": {},
      "triggers": [
        {}
      ],
      "variables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dependencies` | array<object> |  |
| `fieldProperties` | object |  |
| `fields` | array<object> |  |
| `formId` | string |  |
| `id` | string |  |
| `integrations` | array<object> |  |
| `meta` | object |  |
| `rules` | array<object> |  |
| `settings` | object |  |
| `theme` | object |  |
| `triggers` | array<object> |  |
| `variables` | array<object> |  |

## Native endpoint

Through the native MoreApp API, this operation is `POST /api/v1.0/forms/customer/{{customerId}}/forms/{{formId}}/versions` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-form-version.md) for the provider-specific parameters and requirements.

