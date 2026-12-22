# <img src="https://images.mindcloud.co/apps/icons/git-book_1776794047996.png" alt="GitBook logo" width="28" height="28"> GitBook: Universal API

Manage GitBook spaces, sites, content, and permissions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gitBook/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gitbook.com
- **Vendor API docs:** https://gitbook.com/docs/developers/gitbook-api/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Change Request](actions/create-change-request.md) | create | Creates a new change request in GitBook. |
| [List Change Requests](actions/list-change-requests.md) | read | Retrieves change requests from a GitBook space. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in GitBook. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection's details from GitBook. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from a GitBook organization. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in GitBook. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Files](actions/list-space-files.md) | read | Retrieves files from a GitBook space. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves members from a GitBook organization. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from GitBook by ID. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations available to the GitBook user. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space Page](actions/get-space-page.md) | read | Retrieves a page from a GitBook space. |
| [List Space Pages](actions/list-space-pages.md) | read | Retrieves pages from a GitBook space. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Site](actions/search-site.md) | read | Finds content in a GitBook site by query. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in GitBook. |
| [Get Site](actions/get-site.md) | read | Retrieves a site's details from GitBook. |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from a GitBook organization. |
| [Update Site](actions/update-site.md) | update | Updates an existing site in GitBook. |

### Site Space

| Action | Operation | Description |
| --- | --- | --- |
| [Add Space To Site](actions/add-space-to-site.md) | create | Adds an existing space to a GitBook site. |
| [List Site Spaces](actions/list-site-spaces.md) | read | Retrieves spaces attached to a GitBook site. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in GitBook. |
| [Get Space](actions/get-space.md) | read | Retrieves a space's details from GitBook. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from a GitBook organization. |
| [Update Space](actions/update-space.md) | update | Updates an existing space in GitBook. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from GitBook. |

