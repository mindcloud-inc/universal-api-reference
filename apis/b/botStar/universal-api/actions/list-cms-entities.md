# BotStar: List CMS Entities



```
POST https://connect.mindcloud.co/v2/universal/apps/botStar/actions/list-cms-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotStar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botStar/actions/list-cms-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botStar/actions/list-cms-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes |  |
| `env` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "fields": [
            {
              "data_type": "string",
              "name": "Ava Chen",
              "options": {
                "entity_id": "string",
                "predefined_data": [
                  {
                    "label": "string",
                    "value": "string"
                  }
                ]
              },
              "unique_name": "Ava Chen"
            }
          ],
          "id": "string",
          "name": "Ava Chen"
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
| `[].fields[].data_type` | string |  |
| `[].fields[].name` | string |  |
| `[].fields[].options.entity_id` | string |  |
| `[].fields[].options.predefined_data[].label` | string |  |
| `[].fields[].options.predefined_data[].value` | string |  |
| `[].fields[].unique_name` | string |  |
| `[].id` | string |  |
| `[].name` | string |  |

## Native endpoint

Through the native BotStar API, this operation is `GET /bots/:botId/cms_entities` (base URL `https://apis.botstar.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cms-entities.md) for the provider-specific parameters and requirements.

