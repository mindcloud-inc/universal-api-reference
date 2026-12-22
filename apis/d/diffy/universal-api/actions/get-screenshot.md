# Diffy: Get Screenshot

Retrieves a single screenshot from Diffy.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-screenshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-screenshot/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-screenshot/run', {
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
| `id` | number | yes | Screenshot ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseline": true,
      "baseUrl": "https://example.com",
      "date": 1,
      "environment": "string",
      "name": "Ava Chen",
      "project": {},
      "state": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseline` | boolean | Whether this screenshot is the baseline. |
| `baseUrl` | string | Base URL for the screenshot run. |
| `date` | number | Screenshot creation timestamp. |
| `environment` | string | Screenshot environment. |
| `name` | string | Screenshot name. |
| `project` | object | Owning project summary. |
| `state` | number | Screenshot state code. |

## Native endpoint

Through the native Diffy API, this operation is `GET /snapshots/:id` (base URL `https://app.diffy.website/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-screenshot.md) for the provider-specific parameters and requirements.

