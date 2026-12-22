# Tabidoo: Get Template

Retrieves a template from the Tabidoo marketplace.

```
POST https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tabidoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | The Tabidoo template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "description": "string",
      "descriptionI18n": {
        "cz": "string",
        "en": "string"
      },
      "downloadCount": 1,
      "id": "string",
      "languages": [
        [
          "string"
        ]
      ],
      "name": "Ava Chen",
      "namesI18n": {
        "cz": "Ava Chen",
        "en": "Ava Chen"
      },
      "perex": "string",
      "perexI18n": {
        "cz": "string",
        "en": "string"
      },
      "pricing": {
        "model": 1,
        "priceCzk": 1,
        "priceEur": 1,
        "priceUsd": 1
      },
      "screenshots": [
        [
          {}
        ]
      ],
      "style": {
        "background": "string",
        "foreground": "string",
        "icon": "string",
        "imageUrl": "https://example.com"
      },
      "tables": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `description` | string |  |
| `descriptionI18n` | object |  |
| `descriptionI18n.cz` | string |  |
| `descriptionI18n.en` | string |  |
| `downloadCount` | number |  |
| `id` | string |  |
| `languages[]` | array<string> |  |
| `name` | string |  |
| `namesI18n` | object |  |
| `namesI18n.cz` | string |  |
| `namesI18n.en` | string |  |
| `perex` | string |  |
| `perexI18n` | object |  |
| `perexI18n.cz` | string |  |
| `perexI18n.en` | string |  |
| `pricing` | object |  |
| `pricing.model` | number |  |
| `pricing.priceCzk` | number |  |
| `pricing.priceEur` | number |  |
| `pricing.priceUsd` | number |  |
| `screenshots[]` | array<object> |  |
| `screenshots[].url` | string |  |
| `style` | object |  |
| `style.background` | string |  |
| `style.foreground` | string |  |
| `style.icon` | string |  |
| `style.imageUrl` | string |  |
| `tables[]` | array<object> |  |
| `tables[].icon` | string |  |
| `tables[].name` | string |  |
| `tables[].namesI18n` | object |  |
| `tables[].namesI18n.cz` | string |  |
| `tables[].namesI18n.en` | string |  |

## Native endpoint

Through the native Tabidoo API, this operation is `GET /templates/:templateId` (base URL `https://app.tabidoo.cloud/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

