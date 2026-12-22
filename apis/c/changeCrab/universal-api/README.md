# <img src="https://images.mindcloud.co/apps/icons/change-crab_1774901586465.png" alt="ChangeCrab logo" width="28" height="28"> ChangeCrab: Universal API

ChangeCrab lets teams manage product changelogs, categories, and posts through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/changeCrab/latest
- **Category:** Support / Customer Success
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://changecrab.com
- **Vendor API docs:** https://changecrab.com/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Changelog](actions/get-changelog.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/get-changelog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "e.g. product-updates"
  }
}'
```

## Actions (10)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories for a changelog from ChangeCrab. |

### Changelog

| Action | Operation | Description |
| --- | --- | --- |
| [Create Changelog](actions/create-changelog.md) | create | Creates a new changelog in ChangeCrab. |
| [Delete Changelog](actions/delete-changelog.md) | delete | Deletes an existing changelog from ChangeCrab. |
| [Get Changelog](actions/get-changelog.md) | read | Retrieves a changelog from ChangeCrab. |
| [List Changelogs](actions/list-changelogs.md) | read | Retrieves changelogs from ChangeCrab. |
| [Update Changelog](actions/update-changelog.md) | update | Updates an existing changelog in ChangeCrab. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in ChangeCrab. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from ChangeCrab. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts for a changelog from ChangeCrab. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in ChangeCrab. |

