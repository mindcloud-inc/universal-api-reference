# Porsline: Create Variables



```
POST https://connect.mindcloud.co/v2/universal/apps/porsline/actions/create-variables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Porsline `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porsline/actions/create-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "survey_id": 1,
    "variables": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/porsline/actions/create-variables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "survey_id": 1,
      "variables": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `survey_id` | number | yes | The id of the target survey. |
| `variables` | list<object> | yes | List of variable objects. Each item should include name, variableSource, type, and optionally hasResponse. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `variables` | array<object> |  |

## Native endpoint

Through the native Porsline API, this operation is `POST /api/surveys/:survey_id/variables/` (base URL `https://survey.porsline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-variables.md) for the provider-specific parameters and requirements.

