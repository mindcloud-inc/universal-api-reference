# <img src="https://images.mindcloud.co/apps/icons/recur-post_1775847688057.png" alt="RecurPost logo" width="28" height="28"> RecurPost: Universal API

Connect profiles, manage libraries, schedule posts, and generate content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recurPost/latest
- **Category:** Marketing / Social Media
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recurpost.com/
- **Vendor API docs:** https://developers.recurpost.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [User Login](actions/user-login.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/user-login/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Ai Content

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Content with AI](actions/generate-content-with-ai.md) | create | Generates social content with AI in RecurPost. |

### Generated Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image with AI](actions/generate-image-with-ai.md) | create | Generates an image with AI in RecurPost. |

### Library

| Action | Operation | Description |
| --- | --- | --- |
| [List Libraries](actions/list-libraries.md) | read | Retrieves content libraries from RecurPost. |

### Library Content

| Action | Operation | Description |
| --- | --- | --- |
| [Add Content to Library](actions/add-content-to-library.md) | create | Creates library content in RecurPost. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Post Content](actions/post-content.md) | create | Creates a social post in RecurPost. |

### Post History Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Post History](actions/list-post-history.md) | read | Retrieves post history from RecurPost by social account. |

### Social Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Social Accounts](actions/list-social-accounts.md) | read | Retrieves social accounts from RecurPost. |

### Social Account Connection Url

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Social Account URLs](actions/connect-social-account-urls.md) | read | Retrieves social account connection URLs from RecurPost. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [User Login](actions/user-login.md) | read | Verifies RecurPost API credentials. |

