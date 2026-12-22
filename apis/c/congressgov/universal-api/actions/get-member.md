# Congress.gov: Get Member

Retrieves a member from Congress.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Congress.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bioguideId": "L000174"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bioguideId": "L000174"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bioguideId` | string | yes | The bioguide identifier for the congressional member. For example, L000174. Example: `L000174`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "member": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `member` | object |  |
| `request` | object |  |

## Native endpoint

Through the native Congress.gov API, this operation is `GET /member/:bioguideId` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member.md) for the provider-specific parameters and requirements.

