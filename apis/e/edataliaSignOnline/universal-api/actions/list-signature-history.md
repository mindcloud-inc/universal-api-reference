# edatalia Sign Online: List Signature History

Retrieves signature history from edatalia Sign Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/list-signature-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a edatalia Sign Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/list-signature-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/list-signature-history/run', {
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
| `limit` | number | no | Maximum number of history items to return. Provider maximum is 100. Default: `50`. |
| `offset` | number | no | Number of history items to skip. |
| `reference` | string | no | Filter history by envelope reference. |
| `documentSetName` | string | no | Filter history by envelope name. |
| `recipientEmail` | string | no | Filter history by recipient email. |
| `onlyCurrentUser` | boolean | no | When true, only return envelopes for the current authenticated user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentSetName": "Ava Chen",
      "downloaded": true,
      "id": "string",
      "itemDateTime": "2026-05-07T12:00:00.000Z",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentSetName` | string |  |
| `downloaded` | boolean |  |
| `id` | string |  |
| `itemDateTime` | date |  |
| `status` | number |  |

## Native endpoint

Through the native edatalia Sign Online API, this operation is `GET /PSC/v40/History` (base URL `https://restapi.firmar.online`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-signature-history.md) for the provider-specific parameters and requirements.

