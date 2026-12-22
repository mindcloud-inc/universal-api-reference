# <img src="https://images.mindcloud.co/apps/icons/images-5_1774036135639.png" alt="Helpjuice logo" width="28" height="28"> Helpjuice: Universal API

Manage Helpjuice knowledge base articles, categories, users, settings, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/helpjuice/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://helpjuice.com/
- **Vendor API docs:** https://help.helpjuice.com/using-api-v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Settings](actions/get-account-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/get-account-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Settings](actions/get-account-settings.md) | read | Retrieves account settings from Helpjuice. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Helpjuice. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Helpjuice. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in Helpjuice. |
| [Delete Article](actions/delete-article.md) | delete | Deletes an existing article from Helpjuice. |
| [Downvote Article](actions/downvote-article.md) | update | Downvotes an article in Helpjuice. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from Helpjuice. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from Helpjuice. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in Helpjuice. |
| [Upvote Article](actions/upvote-article.md) | update | Upvotes an article in Helpjuice. |

### Article Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Article Analytics](actions/list-article-analytics.md) | read | Retrieves article analytics from Helpjuice. |

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [List Backups](actions/list-backups.md) | read | Retrieves backups from Helpjuice. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Helpjuice. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Helpjuice. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Helpjuice. |
| [List Category Analytics](actions/list-category-analytics.md) | read | Retrieves category analytics from Helpjuice. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Helpjuice. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Helpjuice. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Helpjuice. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Helpjuice. |
| [List Group Analytics](actions/list-group-analytics.md) | read | Retrieves group analytics from Helpjuice. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Helpjuice. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Helpjuice. |

### Search Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Search Analytics](actions/list-search-analytics.md) | read | Retrieves search analytics from Helpjuice. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search KB](actions/search-kb.md) | read | Finds articles in Helpjuice by search query. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Activate User](actions/activate-user.md) | update | Activates a user in Helpjuice. |
| [Create User](actions/create-user.md) | create | Creates a new user in Helpjuice. |
| [Deactivate User](actions/deactivate-user.md) | update | Deactivates a user in Helpjuice. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Helpjuice. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Helpjuice. |
| [List Group Users](actions/list-group-users.md) | read | Retrieves users in a Helpjuice group. |
| [List User Analytics](actions/list-user-analytics.md) | read | Retrieves user analytics from Helpjuice. |
| [List Users](actions/list-users.md) | read | Retrieves users from Helpjuice. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Helpjuice. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Helpjuice. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Helpjuice. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Helpjuice. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Helpjuice. |
| [Test Webhook](actions/test-webhook.md) | create | Tests a webhook in Helpjuice. |
| [Toggle Webhook](actions/toggle-webhook.md) | update | Toggles a webhook in Helpjuice. |

