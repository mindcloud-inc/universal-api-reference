# <img src="https://images.mindcloud.co/apps/icons/download-4_1774984949248.png" alt="Siteleaf logo" width="28" height="28"> Siteleaf: Universal API

A friendly CMS for static sites with a headless API for content, publishing, and source-file management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/siteleaf/latest
- **Category:** Website & App Building / CMS
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.siteleaf.com/
- **Vendor API docs:** https://learn.siteleaf.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/siteleaf/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Categories](actions/list-post-categories.md) | read | Retrieves post categories from Siteleaf. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Siteleaf. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from Siteleaf. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from Siteleaf. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Siteleaf. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in Siteleaf. |

### Collection File

| Action | Operation | Description |
| --- | --- | --- |
| [List Collection Files](actions/list-collection-files.md) | read | Retrieves collection files from Siteleaf. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Siteleaf. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Siteleaf. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Siteleaf. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Siteleaf. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Siteleaf. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Replace File](actions/create-or-replace-file.md) | update | Creates or replaces a file in Siteleaf. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Siteleaf. |
| [Get Files](actions/get-files.md) | read | Retrieves files or directory contents from Siteleaf. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Listen to Job](actions/listen-to-job.md) | read | Retrieves a job status stream from Siteleaf. |
| [Publish Site](actions/publish-site.md) | create | Publishes a site in Siteleaf. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Siteleaf. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Siteleaf. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Siteleaf. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Siteleaf. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Siteleaf. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Siteleaf. |
| [Delete Site](actions/delete-site.md) | delete | Deletes an existing site from Siteleaf. |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Siteleaf. |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from Siteleaf. |
| [Update Site](actions/update-site.md) | update | Updates an existing site in Siteleaf. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Tags](actions/list-post-tags.md) | read | Retrieves post tags from Siteleaf. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from Siteleaf. |
| [List Users](actions/list-users.md) | read | Retrieves users from Siteleaf. |

