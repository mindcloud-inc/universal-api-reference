# <img src="https://images.mindcloud.co/apps/icons/bot-star_1774634535871.png" alt="BotStar logo" width="28" height="28"> BotStar: Universal API

Build chatbots and manage bot content and audiences

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/botStar/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://botstar.com/
- **Vendor API docs:** https://apis.botstar.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botStar/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create |  |
| [Get Bot](actions/get-bot.md) | read |  |
| [List Bots](actions/list-bots.md) | read |  |
| [Publish Bot](actions/publish-bot.md) | update |  |

### Bot Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Attribute](actions/create-bot-attribute.md) | create |  |
| [Delete Bot Attribute](actions/delete-bot-attribute.md) | delete |  |
| [List Bot Attributes](actions/list-bot-attributes.md) | read |  |
| [Update Bot Attribute](actions/update-bot-attribute.md) | update |  |

### Cms Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create CMS Entity](actions/create-cms-entity.md) | create |  |
| [Delete CMS Entity](actions/delete-cms-entity.md) | delete |  |
| [Get CMS Entity](actions/get-cms-entity.md) | read |  |
| [List CMS Entities](actions/list-cms-entities.md) | read |  |
| [Update CMS Entity](actions/update-cms-entity.md) | update |  |

### Cms Entity Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create CMS Entity Fields](actions/create-cms-entity-fields.md) | create |  |
| [Delete CMS Entity Fields](actions/delete-cms-entity-fields.md) | delete |  |
| [Update CMS Entity Fields](actions/update-cms-entity-fields.md) | update |  |

### Cms Entity Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create CMS Entity Item](actions/create-cms-entity-item.md) | create |  |
| [Delete CMS Entity Item](actions/delete-cms-entity-item.md) | delete |  |
| [Get CMS Entity Item](actions/get-cms-entity-item.md) | read |  |
| [List CMS Entity Items](actions/list-cms-entity-items.md) | read |  |
| [Update CMS Entity Item](actions/update-cms-entity-item.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |
| [Update User Attributes](actions/update-user-attributes.md) | update |  |

### User Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Attribute](actions/create-user-attribute.md) | create |  |

