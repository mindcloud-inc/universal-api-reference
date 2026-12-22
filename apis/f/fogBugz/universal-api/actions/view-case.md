# FogBugz: View Case

Retrieves case details from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/view-case/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/view-case/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ixBug": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/view-case/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ixBug": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ixBug` | number | yes | The case you want to view. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ixBug": 1,
      "operations": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ixBug` | number | Case ID. |
| `operations` | array<string> | Available case operations for the current user. |

## Native endpoint

Through the native FogBugz API, this operation is `POST /viewCase` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-case.md) for the provider-specific parameters and requirements.

