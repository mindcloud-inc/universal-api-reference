# The Org: Find Manager

Finds a manager in The Org by email or LinkedIn URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/find-manager/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Org `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/find-manager/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/find-manager/run', {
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
| `email` | string | no | Email address of the person. |
| `linked_in_url` | string | no | LinkedIn profile URL of the person. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "manager": {},
        "position": {}
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.manager` | object | Resolved manager details |
| `data.position` | object | Matched position details |

## Native endpoint

Through the native The Org API, this operation is `GET /v1.1/companies/org-chart/managers` (base URL `https://api.theorg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-manager.md) for the provider-specific parameters and requirements.

