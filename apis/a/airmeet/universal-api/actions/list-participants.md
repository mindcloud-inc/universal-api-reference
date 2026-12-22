# Airmeet: List Participants

Finds participants in a specific Airmeet event.

```
POST https://connect.mindcloud.co/v2/universal/apps/airmeet/actions/list-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airmeet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airmeet/actions/list-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "airmeetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airmeet/actions/list-participants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "airmeetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `airmeetId` | string | yes | The Airmeet event ID. |
| `emailIds` | string | no | One or more comma-separated participant email addresses to filter by. |
| `pageNumber` | number | no | Page number of participants to fetch. |
| `resultSize` | number | no | Maximum number of participants to return per page. |
| `sortingDirection` | string | no | Sort direction, typically ASC or DESC. |
| `sortingKey` | string | no | Participant sorting column such as name, email, or registrationDate. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Airmeet API returns.

## Native endpoint

Through the native Airmeet API, this operation is `GET /airmeet/{airmeetId}/participants` (base URL `https://api-gateway-prod.us.airmeet.com/prod`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-participants.md) for the provider-specific parameters and requirements.

