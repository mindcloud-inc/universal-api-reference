# Aqara Home for KR: Get Position Details

Retrieves position details from Aqara Home for KR.

```
POST https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/get-position-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aqara Home for KR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/get-position-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "positionIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/get-position-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "positionIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `positionIds[]` | array<string> | yes | Position ID array. Maximum 50 values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTime": 1,
      "description": "string",
      "parentPositionId": "string",
      "positionId": "string",
      "positionName": "Ava Chen",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | number |  |
| `description` | string |  |
| `parentPositionId` | string |  |
| `positionId` | string |  |
| `positionName` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Aqara Home for KR API, this operation is `POST v3.0/open/api` (base URL `https://open-kr.aqara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-position-details.md) for the provider-specific parameters and requirements.

