# Tally: List Form Questions



```
POST https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tally `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "fields": [
        {
          "blockGroupUuid": "string",
          "questionType": "string",
          "title": "string",
          "type": "string",
          "uuid": "string"
        }
      ],
      "formId": "string",
      "id": "string",
      "isDeleted": true,
      "isTitleModifiedByUser": true,
      "numberOfResponses": 1,
      "title": "string",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `fields[].blockGroupUuid` | string |  |
| `fields[].questionType` | string |  |
| `fields[].title` | string |  |
| `fields[].type` | string |  |
| `fields[].uuid` | string |  |
| `formId` | string |  |
| `id` | string |  |
| `isDeleted` | boolean |  |
| `isTitleModifiedByUser` | boolean |  |
| `numberOfResponses` | number |  |
| `title` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Tally API, this operation is `GET forms/:formId/questions` (base URL `https://api.tally.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-questions.md) for the provider-specific parameters and requirements.

