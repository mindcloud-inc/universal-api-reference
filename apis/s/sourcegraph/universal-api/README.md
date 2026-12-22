# <img src="https://images.mindcloud.co/apps/icons/sourcegraph_1776799430191.png" alt="Sourcegraph logo" width="28" height="28"> Sourcegraph: Universal API

Search, navigate, and analyze code across repositories

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sourcegraph/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sourcegraph.com
- **Vendor API docs:** https://sourcegraph.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sourcegraph/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization By Name](actions/get-organization-by-name.md) | read | Retrieves an organization from Sourcegraph by name. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Search](actions/create-saved-search.md) | create | Creates a saved search in Sourcegraph. |
| [Create Search Context](actions/create-search-context.md) | create | Creates a search context in Sourcegraph. |
| [Delete Saved Search](actions/delete-saved-search.md) | delete | Deletes a saved search from Sourcegraph. |
| [Delete Search Context](actions/delete-search-context.md) | delete | Deletes a search context from Sourcegraph. |
| [Get Search Context By Spec](actions/get-search-context-by-spec.md) | read | Retrieves a search context from Sourcegraph by spec. |
| [List Saved Searches](actions/list-saved-searches.md) | read | Retrieves saved searches from Sourcegraph. |
| [List Search Contexts](actions/list-search-contexts.md) | read | Retrieves search contexts from Sourcegraph. |
| [Parse Search Query](actions/parse-search-query.md) | read | Parses a search query in Sourcegraph. |
| [Run Search](actions/run-search.md) | read | Runs a search in Sourcegraph. |
| [Update Saved Search](actions/update-saved-search.md) | update | Updates a saved search in Sourcegraph. |
| [Update Search Context](actions/update-search-context.md) | update | Updates a search context in Sourcegraph. |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository By Name](actions/get-repository-by-name.md) | read | Retrieves a repository from Sourcegraph by name. |
| [List Repositories](actions/list-repositories.md) | read | Retrieves repositories from Sourcegraph. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Configuration](actions/get-client-configuration.md) | read | Retrieves client configuration from Sourcegraph. |
| [Get Namespace By Name](actions/get-namespace-by-name.md) | read | Retrieves a namespace from Sourcegraph by name. |
| [Get Site Info](actions/get-site-info.md) | read | Retrieves site information from Sourcegraph. |
| [Get Viewer Settings](actions/get-viewer-settings.md) | read | Retrieves viewer settings from Sourcegraph. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Sourcegraph. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User By Username](actions/get-user-by-username.md) | read | Retrieves a user from Sourcegraph by username. |

