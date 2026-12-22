# <img src="https://images.mindcloud.co/apps/icons/makeswift_1775073820098.png" alt="Makeswift logo" width="28" height="28"> Makeswift: Universal API

Makeswift app for managing sites, pages, locales, and routes through the official Makeswift REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/makeswift/latest
- **Category:** Website & App Building / CMS
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.makeswift.com/
- **Vendor API docs:** https://docs.makeswift.com/developer/reference/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Locale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Locale](actions/create-locale.md) | create | Creates a new locale for a site in Makeswift. |
| [Delete Locale](actions/delete-locale.md) | delete | Deletes an existing locale from Makeswift. |
| [Get Locale](actions/get-locale.md) | read | Retrieves a locale from Makeswift. |
| [List Locales](actions/list-locales.md) | read | Retrieves locales for a site from Makeswift. |
| [Restore Locale](actions/restore-locale.md) | update | Restores a deleted locale in Makeswift. |
| [Update Locale](actions/update-locale.md) | update | Updates an existing locale in Makeswift. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page for a site in Makeswift. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Makeswift. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Makeswift. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages for a site from Makeswift. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Makeswift. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Create Route](actions/create-route.md) | create |  |
| [Delete Route](actions/delete-route.md) | delete |  |
| [Get Route](actions/get-route.md) | read |  |
| [List Routes](actions/list-routes.md) | read |  |
| [Update Route](actions/update-route.md) | update |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Makeswift. |
| [Delete Site](actions/delete-site.md) | delete | Deletes an existing site from Makeswift. |
| [Duplicate Site](actions/duplicate-site.md) | create | Creates a copy of a site in Makeswift. |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Makeswift. |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from Makeswift. |
| [Update Site](actions/update-site.md) | update | Updates an existing site in Makeswift. |

