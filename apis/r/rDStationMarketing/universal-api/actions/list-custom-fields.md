# RD Station Marketing: List Custom Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-custom-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": [
        {
          "apiIdentifier": "string",
          "customField": true,
          "dataType": "string",
          "label": {
            "default": "string"
          },
          "name": {
            "default": "Ava Chen"
          },
          "presentationType": "string",
          "uuid": "string",
          "validationRules": {
            "validOptions": [
              {
                "value": "string"
              }
            ]
          }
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
| `fields[].apiIdentifier` | string |  |
| `fields[].customField` | boolean |  |
| `fields[].dataType` | string |  |
| `fields[].label.default` | string |  |
| `fields[].name.default` | string |  |
| `fields[].presentationType` | string |  |
| `fields[].uuid` | string |  |
| `fields[].validationRules.validOptions[].value` | string |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/contacts/fields` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-fields.md) for the provider-specific parameters and requirements.

