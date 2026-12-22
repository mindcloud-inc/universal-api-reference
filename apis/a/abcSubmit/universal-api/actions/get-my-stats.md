# AbcSubmit: Get My Stats

Retrieves your current AbcSubmit plan usage.

```
POST https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/get-my-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AbcSubmit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/get-my-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/get-my-stats/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "formsCount": 1,
      "mailsSentDaily": 1,
      "storageNumFiles": 1,
      "storageQuota": 1,
      "submissionsCount": 1,
      "subuserAccounts": 1,
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formsCount` | number |  |
| `mailsSentDaily` | number |  |
| `storageNumFiles` | number |  |
| `storageQuota` | number |  |
| `submissionsCount` | number |  |
| `subuserAccounts` | number |  |
| `userId` | number |  |

## Native endpoint

Through the native AbcSubmit API, this operation is `GET /api/v1/users/my-stats` (base URL `https://www.abcsubmit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-stats.md) for the provider-specific parameters and requirements.

