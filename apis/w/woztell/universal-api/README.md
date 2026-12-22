# <img src="https://images.mindcloud.co/apps/icons/id-bp9m1os-u-1773858796640_1773858801820.jpeg" alt="Woztell logo" width="28" height="28"> Woztell: Universal API

Manage Woztell channels, members, and chatbot conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/woztell/latest
- **Category:** Communication / Team Messaging
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://woztell.com
- **Vendor API docs:** https://doc.woztell.com/open-api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App Info](actions/get-app-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-app-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from your Woztell workspace. |

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Info](actions/get-app-info.md) | read | Retrieves app information from your Woztell workspace. |

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audience](actions/create-audience.md) | create | Creates an audience in your Woztell workspace. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from your Woztell workspace. |
| [Update Audience](actions/update-audience.md) | update | Updates an audience in your Woztell workspace. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a channel in your Woztell workspace. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from your Woztell workspace. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation History](actions/list-conversation-history.md) | read | Retrieves conversation history from your Woztell workspace. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files from your Woztell workspace. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from your Woztell workspace. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Locale Groups](actions/list-locale-groups.md) | read | Retrieves locale groups from your Woztell workspace. |
| [List Priority Groups](actions/list-priority-groups.md) | read | Retrieves priority groups from your Woztell workspace. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Installed Integration](actions/get-installed-integration.md) | read | Retrieves an installed integration from your Woztell workspace. |
| [List App Integrations](actions/list-app-integrations.md) | read | Retrieves app integrations from your Woztell workspace. |
| [List Installed Integrations](actions/list-installed-integrations.md) | read | Retrieves installed integrations from your Woztell workspace. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Search Members](actions/search-members.md) | read | Finds members in your Woztell workspace. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from your Woztell workspace. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Nodes](actions/list-nodes.md) | read | Retrieves nodes from your Woztell workspace. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member from your Woztell workspace. |

### Subscriptionpush

| Action | Operation | Description |
| --- | --- | --- |
| [Create Broadcast](actions/create-broadcast.md) | create | Creates a broadcast in your Woztell workspace. |
| [List Subscription Pushes](actions/list-subscription-pushes.md) | read | Retrieves subscription pushes from your Woztell workspace. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Background Task](actions/get-background-task.md) | read | Retrieves a background task from your Woztell workspace. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses](actions/list-responses.md) | read | Retrieves responses from your Woztell workspace. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from your Woztell workspace. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from your Woztell workspace. |

### Tree

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tree](actions/create-tree.md) | create | Creates a tree in your Woztell workspace. |
| [Get Tree](actions/get-tree.md) | read | Retrieves a tree from your Woztell workspace. |
| [List Trees](actions/list-trees.md) | read | Retrieves trees from your Woztell workspace. |
| [Update Tree](actions/update-tree.md) | update | Updates a tree in your Woztell workspace. |

### Triggers

| Action | Operation | Description |
| --- | --- | --- |
| [List Triggers](actions/list-triggers.md) | read | Retrieves triggers from your Woztell workspace. |

