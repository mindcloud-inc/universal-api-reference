# LabsMobile: HLR Check

Checks mobile number status and availability with LabsMobile HLR lookup.

```
POST https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/hlr-check/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LabsMobile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/hlr-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "numbers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/hlr-check/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "numbers": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `numbers` | string | yes | One or more comma-separated phone numbers in E.164 format. |
| `type` | string | no | HLR check type such as status, network, or format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "credits": 1,
      "error": "string",
      "numbers": [
        {}
      ],
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `credits` | number |  |
| `error` | string |  |
| `numbers` | array<object> |  |
| `result` | string |  |

## Native endpoint

Through the native LabsMobile API, this operation is `GET /hlr` (base URL `https://api.labsmobile.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/hlr-check.md) for the provider-specific parameters and requirements.

