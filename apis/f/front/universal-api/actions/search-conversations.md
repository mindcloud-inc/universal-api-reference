# Front: Search Conversations

Finds conversations in Front by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/front/actions/search-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Front `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/front/actions/search-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "billing issue"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/front/actions/search-conversations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "billing issue"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Example: `billing issue`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee": [
        "string"
      ],
      "createdAt": [
        1
      ],
      "id": [
        "string"
      ],
      "isPrivate": [
        true
      ],
      "links": [
        [
          "https://example.com"
        ]
      ],
      "recipient": [
        {
          "handle": [
            "string"
          ],
          "links": [
            {
              "related": [
                {
                  "contact": [
                    "https://example.com"
                  ]
                }
              ]
            }
          ],
          "name": [
            "Ava Chen"
          ],
          "role": [
            "string"
          ]
        }
      ],
      "scheduledReminders": [
        [
          "string"
        ]
      ],
      "status": [
        "string"
      ],
      "statusCategory": [
        "string"
      ],
      "statusId": [
        "string"
      ],
      "subject": [
        "string"
      ],
      "tags": [
        [
          {}
        ]
      ],
      "ticketIds": [
        [
          "string"
        ]
      ],
      "updatedAt": [
        1
      ],
      "waitingSince": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee[]` | string |  |
| `createdAt[]` | number |  |
| `id[]` | string |  |
| `isPrivate[]` | boolean |  |
| `links[]` | array<string> |  |
| `links[].related[].comments[]` | string |  |
| `links[].related[].events[]` | string |  |
| `links[].related[].followers[]` | string |  |
| `links[].related[].inboxes[]` | string |  |
| `links[].related[].lastMessage[]` | string |  |
| `links[].related[].messages[]` | string |  |
| `links[].self[]` | string |  |
| `recipient[].handle[]` | string |  |
| `recipient[].links[].related[].contact[]` | string |  |
| `recipient[].name[]` | string |  |
| `recipient[].role[]` | string |  |
| `scheduledReminders[]` | array<string> |  |
| `status[]` | string |  |
| `statusCategory[]` | string |  |
| `statusId[]` | string |  |
| `subject[]` | string |  |
| `tags[]` | array<object> |  |
| `ticketIds[]` | array<string> |  |
| `updatedAt[]` | number |  |
| `waitingSince[]` | number |  |

## Native endpoint

Through the native Front API, this operation is `GET /conversations/search/:query` (base URL `https://api2.frontapp.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-conversations.md) for the provider-specific parameters and requirements.

