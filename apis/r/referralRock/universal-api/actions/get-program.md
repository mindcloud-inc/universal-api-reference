# Referral Rock: Get Program

Retrieves a referral program from Referral Rock by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-program/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-program/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "programName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-program/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "programName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `programName` | string | yes | The name of the referral program to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "directUrl": "https://example.com",
      "id": "string",
      "isActive": true,
      "memberOffer": "string",
      "name": "Ava Chen",
      "referralOffer": "string",
      "title": "string",
      "type": "string",
      "widgetUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `directUrl` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `memberOffer` | string |  |
| `name` | string |  |
| `referralOffer` | string |  |
| `title` | string |  |
| `type` | string |  |
| `widgetUrl` | string |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/program/getsingle` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-program.md) for the provider-specific parameters and requirements.

