# Veracity Learning: Get Agent

Retrieves a Person Object for an agent from Veracity Learning.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/get-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/get-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agent": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/get-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agent": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agent` | object | yes | Agent object used to fetch the expanded person record |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": [
        {}
      ],
      "mbox": [
        "string"
      ],
      "mboxSha1sum": [
        "string"
      ],
      "name": [
        "Ava Chen"
      ],
      "objectType": "string",
      "openid": [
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
| `account` | array<object> | Account identifiers known for the person |
| `mbox` | array<string> | Email identifiers known for the person |
| `mboxSha1sum` | array<string> | SHA1 email identifiers known for the person |
| `name` | array<string> | Names associated with the person |
| `objectType` | string | xAPI object type for the returned agent person |
| `openid` | array<string> | OpenID identifiers known for the person |

## Native endpoint

Through the native Veracity Learning API, this operation is `GET /agents` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent.md) for the provider-specific parameters and requirements.

