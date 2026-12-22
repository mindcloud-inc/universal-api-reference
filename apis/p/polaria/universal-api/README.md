# <img src="https://images.mindcloud.co/apps/icons/polaria_1775600371102.jpeg" alt="Polaria logo" width="28" height="28"> Polaria: Universal API

Manage Polaria brands, contacts, posts, categories, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/polaria/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://polaria.ai
- **Vendor API docs:** https://help.polaria.ai/hc/rest-api?lang=en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Brands](actions/list-brands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polaria/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Brand](actions/create-brand.md) | create | Creates a new brand in Polaria. |
| [Delete Brand](actions/delete-brand.md) | delete | Deletes a brand from Polaria. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Polaria. |
| [Retrieve Brand](actions/retrieve-brand.md) | read | Retrieves a brand from Polaria by API key. |
| [Update Brand](actions/update-brand.md) | update | Updates an existing brand in Polaria. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Polaria. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Polaria brand. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Polaria. |
| [Retrieve Contact by Cookie Token](actions/retrieve-contact-by-cookie-token.md) | read | Retrieves a contact from Polaria by cookie token. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Polaria. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Polaria. |
| [Delete Post](actions/delete-post.md) | delete | Deletes a post from Polaria. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Polaria. |
| [Retrieve Post](actions/retrieve-post.md) | read | Retrieves a post from Polaria. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Polaria. |

### Post Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post Category](actions/create-post-category.md) | create | Creates a new post category in Polaria. |
| [Delete Post Category](actions/delete-post-category.md) | delete | Deletes a post category from Polaria. |
| [List Post Categories](actions/list-post-categories.md) | read | Retrieves post categories from Polaria. |
| [Retrieve Post Category](actions/retrieve-post-category.md) | read | Retrieves a post category from Polaria. |
| [Update Post Category](actions/update-post-category.md) | update | Updates an existing post category in Polaria. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Polaria. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Polaria. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from a Polaria brand. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves a webhook from Polaria. |

