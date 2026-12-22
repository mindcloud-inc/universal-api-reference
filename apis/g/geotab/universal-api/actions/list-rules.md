# Geotab: List Rules

Lists MyGeotab rules. Search by name to find the ID of a rule, such as the fleet’s idling rule.

```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-rules/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Example: `%idling%`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resultsLimit` | number | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeFrom": "string",
      "activeTo": "string",
      "baseType": "string",
      "color": {
        "a": 1,
        "b": 1,
        "g": 1,
        "r": 1
      },
      "comment": "string",
      "condition": {
        "conditionType": "string",
        "id": "string",
        "sequence": "string"
      },
      "groups": [
        {
          "id": "string"
        }
      ],
      "id": "string",
      "monitors": [
        {
          "diagnostic": {
            "id": "string"
          },
          "id": "string",
          "monitorPredicate": "string",
          "monitorType": "string",
          "rule": {
            "id": "string",
            "reason": "string",
            "state": "string"
          }
        }
      ],
      "name": "Ava Chen",
      "reason": "string",
      "state": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeFrom` | string |  |
| `activeTo` | string |  |
| `baseType` | string |  |
| `color.a` | number |  |
| `color.b` | number |  |
| `color.g` | number |  |
| `color.r` | number |  |
| `comment` | string |  |
| `condition.conditionType` | string |  |
| `condition.id` | string |  |
| `condition.sequence` | string |  |
| `groups[].id` | string |  |
| `id` | string |  |
| `monitors[].diagnostic.id` | string |  |
| `monitors[].id` | string |  |
| `monitors[].monitorPredicate` | string |  |
| `monitors[].monitorType` | string |  |
| `monitors[].rule.id` | string |  |
| `monitors[].rule.reason` | string |  |
| `monitors[].rule.state` | string |  |
| `name` | string |  |
| `reason` | string |  |
| `state` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rules.md) for the provider-specific parameters and requirements.

