# Federal Communications Commission: Get Entity Access Token

Retrieves an FCC entity access token.

```
POST https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-entity-access-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Federal Communications Commission `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-entity-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-entity-access-token/run', {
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
| `entityId` | string | no | Unique entity ID. |
| `format` | string | no | Response format. FCC documents json, jsonp, xml. |
| `serviceCode` | string | no | Entity service code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessToken": "string",
      "entityId": "string",
      "serviceCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessToken` | string | Entity access token returned by the FCC Manager API. |
| `entityId` | string | FCC entity identifier. |
| `serviceCode` | string | FCC service code. |

## Native endpoint

Through the native Federal Communications Commission API, this operation is `POST /api/manager/get/entityAccessToken.{format}` (base URL `https://publicfiles.fcc.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-entity-access-token.md) for the provider-specific parameters and requirements.

