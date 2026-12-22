# TVMaze Schedule: Get Person

Retrieves a person from TVMaze by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Required TVmaze person ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `embed` | string | no | Optional embedded resource name, such as castcredits. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "birthday": "2026-05-07T12:00:00.000Z",
      "country": {},
      "deathday": "2026-05-07T12:00:00.000Z",
      "gender": "string",
      "id": 1,
      "image": {},
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Optional embedded resources. |
| `birthday` | date | Birth date. |
| `country` | object | Country object. |
| `deathday` | date | Death date, if applicable. |
| `gender` | string | Gender value. |
| `id` | number | TVmaze person ID. |
| `image` | object | Image object. |
| `name` | string | Person name. |
| `url` | string | TVmaze person URL. |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /people/{{id}}` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

