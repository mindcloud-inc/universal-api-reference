# <img src="https://images.mindcloud.co/apps/icons/jot-url_1775080101986.png" alt="JotUrl logo" width="28" height="28"> JotUrl: Universal API

JotUrl is a link management platform for creating, tracking, and managing branded short URLs, domains, projects, conversion codes, and related analytics through the JotUrl API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jotUrl/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://joturl.com/
- **Vendor API docs:** https://i1.joturl.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Domains](actions/count-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/count-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Count Projects](actions/count-projects.md) | read | Retrieves the number of projects in JotUrl. |
| [Create Project](actions/create-project.md) | create | Creates a new project in JotUrl. |
| [Delete Project](actions/delete-project.md) | delete | Deletes existing projects from JotUrl. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from JotUrl. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from JotUrl. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in JotUrl. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Count Conversion Codes](actions/count-conversion-codes.md) | read | Retrieves the number of conversion codes in JotUrl. |
| [Count Domains](actions/count-domains.md) | read | Retrieves the number of domains in JotUrl. |
| [Count URLs](actions/count-urls.md) | read | Retrieves the number of tracking links in JotUrl. |
| [Create Conversion Code](actions/create-conversion-code.md) | create | Creates a new conversion code in JotUrl. |
| [Create Domain](actions/create-domain.md) | create | Creates a new domain in JotUrl. |
| [Create Watchdog](actions/create-watchdog.md) | create | Creates a new watchdog in JotUrl. |
| [Delete Conversion Code](actions/delete-conversion-code.md) | delete | Deletes conversion codes from JotUrl. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing domain from JotUrl. |
| [Delete URL](actions/delete-url.md) | delete | Deletes tracking links from JotUrl. |
| [Delete Watchdog](actions/delete-watchdog.md) | delete | Deletes a watchdog from JotUrl. |
| [Get Conversion Code](actions/get-conversion-code.md) | read | Retrieves a conversion code from JotUrl. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from JotUrl. |
| [Get Last URL](actions/get-last-url.md) | read | Retrieves recent tracking links from JotUrl. |
| [Get URL](actions/get-url.md) | read | Retrieves a tracking link from JotUrl. |
| [Get Watchdog](actions/get-watchdog.md) | read | Retrieves a watchdog from JotUrl. |
| [Get Watchdog Stats](actions/get-watchdog-stats.md) | read | Retrieves watchdog stats from JotUrl. |
| [List Conversion Codes](actions/list-conversion-codes.md) | read | Retrieves conversion codes from JotUrl. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from JotUrl. |
| [List URLs](actions/list-urls.md) | read | Retrieves tracking links from JotUrl. |
| [Shorten URL](actions/shorten-url.md) | create | Creates a new tracking link in JotUrl. |
| [Suggest URL Alias](actions/suggest-url-alias.md) | read | Retrieves suggested URL aliases from JotUrl. |
| [Update Conversion Code](actions/update-conversion-code.md) | update | Updates an existing conversion code in JotUrl. |
| [Update Domain](actions/update-domain.md) | update | Updates an existing domain in JotUrl. |
| [Update URL](actions/update-url.md) | update | Updates an existing tracking link in JotUrl. |

