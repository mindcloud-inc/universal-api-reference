# <img src="https://images.mindcloud.co/apps/icons/writeathon_1775161243181.png" alt="Writeathon logo" width="28" height="28"> Writeathon: Universal API

Create and organize Writeathon cards, spaces, and writing picks through the official Writeathon integration API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/writeathon/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.writeathon.cn
- **Vendor API docs:** https://guide.writeathon.cn/help/tools/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Append Card](actions/append-card.md) | update | Appends content to an existing Writeathon card. |
| [Create Card](actions/create-card.md) | create | Creates a new card in Writeathon. |
| [Create Card With Attachments](actions/create-card-with-attachments.md) | create | Creates a new Writeathon card with attachments. |
| [Extend Card](actions/extend-card.md) | create | Creates a child card under a Writeathon card. |
| [Extend Card With Attachments](actions/extend-card-with-attachments.md) | create | Creates a child card with attachments in Writeathon. |
| [Get Card By ID](actions/get-card-by-id.md) | read | Retrieves a Writeathon card by ID. |
| [Get Card By Title](actions/get-card-by-title.md) | read | Retrieves a Writeathon card by title. |
| [Get Recent Cards](actions/get-recent-cards.md) | read | Retrieves recently updated cards from Writeathon. |
| [Get Writing Picks](actions/get-writing-picks.md) | read | Retrieves writing picks from the current Writeathon account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Writeathon. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read | Retrieves the user's spaces from Writeathon. |

