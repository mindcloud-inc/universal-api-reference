# Survser: List Surveys



```
POST https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-surveys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-surveys/run', {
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
      "createdAt": "string",
      "displayCount": 1,
      "id": "string",
      "name": "Ava Chen",
      "questions": [
        {}
      ],
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | When the survey was created. |
| `displayCount` | number | How many times the survey has been displayed. |
| `id` | string | The Survser survey ID. |
| `name` | string | The survey name. |
| `questions` | array<object> | Survey question definitions returned by Survser. |
| `status` | string | The survey status. |
| `updatedAt` | string | When the survey was last updated. |

## Native endpoint

Through the native Survser API, this operation is `GET /survey/list` (base URL `https://survser.com/api/public/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-surveys.md) for the provider-specific parameters and requirements.

