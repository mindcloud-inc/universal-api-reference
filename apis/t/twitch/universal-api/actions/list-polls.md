# Twitch: List Polls

Retrieves broadcaster poll records from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-polls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-polls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcasterId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-polls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcasterId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcasterId` | string | yes | ID of the broadcaster whose polls you want to read. Must match the user in the OAuth token. |
| `id` | string | no | Optional poll ID filter. Twitch accepts up to 20 IDs. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "bitsPerVote": 1,
          "bitsVotingEnabled": true,
          "broadcasterId": "string",
          "broadcasterLogin": "string",
          "broadcasterName": "Ava Chen",
          "channelPointsPerVote": 1,
          "channelPointsVotingEnabled": true,
          "choices": [
            {
              "bitsVotes": 1,
              "channelPointsVotes": 1,
              "id": "string",
              "title": "string",
              "votes": 1
            }
          ],
          "duration": 1,
          "endedAt": "string",
          "id": "string",
          "startedAt": "string",
          "status": "string",
          "title": "string"
        }
      ],
      "pagination": {
        "cursor": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Poll rows. |
| `data[].bitsPerVote` | number | Bits cost per vote. |
| `data[].bitsVotingEnabled` | boolean | Whether bits voting is enabled. |
| `data[].broadcasterId` | string | Broadcaster identifier. |
| `data[].broadcasterLogin` | string | Broadcaster login name. |
| `data[].broadcasterName` | string | Broadcaster display name. |
| `data[].channelPointsPerVote` | number | Channel points cost per vote. |
| `data[].channelPointsVotingEnabled` | boolean | Whether channel points voting is enabled. |
| `data[].choices` | array<object> | Poll choice rows. |
| `data[].choices[].bitsVotes` | number | Bits votes for the choice. |
| `data[].choices[].channelPointsVotes` | number | Channel points votes for the choice. |
| `data[].choices[].id` | string | Poll choice identifier. |
| `data[].choices[].title` | string | Poll choice title. |
| `data[].choices[].votes` | number | Total votes for the choice. |
| `data[].duration` | number | Poll duration in seconds. |
| `data[].endedAt` | string | Timestamp when the poll ended. |
| `data[].id` | string | Poll identifier. |
| `data[].startedAt` | string | Timestamp when the poll started. |
| `data[].status` | string | Poll status. |
| `data[].title` | string | Poll question. |
| `pagination` | object | Pagination cursor payload. |
| `pagination.cursor` | string | Cursor for the next page of results. |

## Native endpoint

Through the native Twitch API, this operation is `GET /polls` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-polls.md) for the provider-specific parameters and requirements.

