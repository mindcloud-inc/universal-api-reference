# CreateSend: Get Campaign Summary

Retrieves a campaign summary from CreateSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-campaign-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CreateSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-campaign-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-campaign-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Recipients": 1,
      "TotalOpened": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Recipients` | number | Number of campaign recipients. |
| `TotalOpened` | number | Number of opens recorded. |

## Native endpoint

Through the native CreateSend API, this operation is `GET /campaigns/:campaignId/summary.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-summary.md) for the provider-specific parameters and requirements.

