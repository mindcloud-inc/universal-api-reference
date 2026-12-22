# Twist: List Threads

Retrieves threads from a Twist channel or workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/twist/actions/list-threads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/list-threads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/list-threads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `afterId` | number | no | Limits threads to those with a higher id than the specified id. |
| `asIds` | boolean | no | If enabled, only the ids of the threads are returned. |
| `beforeId` | number | no | Limits threads to those with a lower id than the specified id. |
| `channelId` | number | yes | The id of the channel. |
| `excludeThreadIds` | list<number> | no | Thread ids that should be excluded from the results. |
| `filterBy` | string | no | A filter can be one of attached_to_me or everyone. |
| `isPinned` | boolean | no | If enabled, only pinned threads are returned. |
| `isStarred` | boolean | no | If enabled, only starred threads are returned. |
| `limit` | number | no | Limits the number of threads returned. |
| `newerThanTs` | number | no | Limits threads to those newer than the specified Unix time. |
| `olderThanTs` | number | no | Limits threads to those older than the specified Unix time. |
| `orderBy` | string | no | Either desc or asc based on last_updated. |
| `workspaceId` | number | no | The id of the workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelId": 1,
      "closed": true,
      "commentCount": 1,
      "content": "string",
      "creator": 1,
      "creatorName": "Ava Chen",
      "groups": [
        1
      ],
      "id": 1,
      "inInbox": true,
      "isArchived": true,
      "isSaved": true,
      "lastComment": {
        "channelId": 1,
        "content": "string",
        "creator": 1,
        "creatorName": "Ava Chen",
        "deleted": true,
        "id": 1,
        "objIndex": 1,
        "postedTs": 1,
        "systemMessage": {
          "channelId": 1,
          "channelName": "Ava Chen",
          "initiator": 1,
          "initiatorId": 1,
          "initiatorName": "Ava Chen",
          "type": "string"
        },
        "threadId": 1,
        "version": 1,
        "workspaceId": 1
      },
      "lastEditedTs": 1,
      "lastObjIndex": 1,
      "lastUpdatedTs": 1,
      "participants": [
        1
      ],
      "pinned": true,
      "postedTs": 1,
      "responders": [
        1
      ],
      "snippet": "string",
      "snippetCreator": 1,
      "starred": true,
      "title": "string",
      "version": 1,
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelId` | number |  |
| `closed` | boolean |  |
| `commentCount` | number |  |
| `content` | string |  |
| `creator` | number |  |
| `creatorName` | string |  |
| `groups[]` | number |  |
| `id` | number |  |
| `inInbox` | boolean |  |
| `isArchived` | boolean |  |
| `isSaved` | boolean |  |
| `lastComment.channelId` | number |  |
| `lastComment.content` | string |  |
| `lastComment.creator` | number |  |
| `lastComment.creatorName` | string |  |
| `lastComment.deleted` | boolean |  |
| `lastComment.id` | number |  |
| `lastComment.objIndex` | number |  |
| `lastComment.postedTs` | number |  |
| `lastComment.systemMessage.channelId` | number |  |
| `lastComment.systemMessage.channelName` | string |  |
| `lastComment.systemMessage.initiator` | number |  |
| `lastComment.systemMessage.initiatorId` | number |  |
| `lastComment.systemMessage.initiatorName` | string |  |
| `lastComment.systemMessage.type` | string |  |
| `lastComment.threadId` | number |  |
| `lastComment.version` | number |  |
| `lastComment.workspaceId` | number |  |
| `lastEditedTs` | number |  |
| `lastObjIndex` | number |  |
| `lastUpdatedTs` | number |  |
| `participants[]` | number |  |
| `pinned` | boolean |  |
| `postedTs` | number |  |
| `responders[]` | number |  |
| `snippet` | string |  |
| `snippetCreator` | number |  |
| `starred` | boolean |  |
| `title` | string |  |
| `version` | number |  |
| `workspaceId` | number |  |

## Native endpoint

Through the native Twist API, this operation is `GET /threads/get` (base URL `https://api.twist.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-threads.md) for the provider-specific parameters and requirements.

