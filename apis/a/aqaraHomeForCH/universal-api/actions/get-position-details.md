# Aqara Home for CH: Get Position Details

Retrieves Aqara Home for CH position details by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForCH/actions/get-position-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aqara Home for CH `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForCH/actions/get-position-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForCH/actions/get-position-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | object | yes | Aqara request data object for the selected intent. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTime": "string",
      "description": "string",
      "parentPositionId": "string",
      "positionId": "string",
      "positionName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | string | Create time. |
| `description` | string | Position description. |
| `parentPositionId` | string | Parent position id. |
| `positionId` | string | Position id. |
| `positionName` | string | Position name. |

## Native endpoint

Through the native Aqara Home for CH API, this operation is `POST /v3.0/open/api` (base URL `https://open-cn.aqara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-position-details.md) for the provider-specific parameters and requirements.

