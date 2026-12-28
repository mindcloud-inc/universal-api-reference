# Spiro.ai: Native API Reference

A consolidated summary of Spiro.ai's API configuration, with links to official documentation.

- **Official docs:** https://developers.spiro.ai/
- **OpenAPI specification:** https://developers.spiro.ai/api/docs/v1/openapi.json
- **API base URL:** `https://api.spiro.ai`

## Authentication

### OAuth 2.0

### Credentials

- **Client ID:** `clientId` · required · Enter the Client ID from your organization’s Spiro authorization.
- **Client Secret:** `clientSecret` · required · Enter the Client Secret generated with this Client ID in Spiro.

Register an OAuth application with the provider to obtain client credentials and configure its redirect URI.

1. Send the user to https://engine.spiro.ai/oauth/authorize to approve access.
2. Exchange the returned authorization code with a POST request to https://engine.spiro.ai/oauth/token.
3. Send the resulting access token as `Authorization: Bearer <accessToken>` on API requests.

Requested scopes: `admin`.

The flow supports refresh tokens. Refresh expired access tokens with a POST request to https://engine.spiro.ai/oauth/token.

[Official authentication documentation](https://developers.spiro.ai/#section/API-Reference/Generating-an-Access-Token)

## API conventions

Shared headers:

| Header | Value |
| --- | --- |
| `Accept` | `application/vnd.api+json` |
| `Content-Type` | `application/vnd.api+json` |

Responses from this API use JSON. Response data is read from `data`. The total page count is read from `meta.pagination.total_pages`. The current page number is read from `meta.pagination.current_page`.

## Pagination

Use `page[size]` in the query string to set the page size. Use `page[number]` in the query string to choose the page; numbering starts at 1.

## Sorting

Set the sort field with `sort` in the query string. Use `ascending` for ascending order and `-` for descending order. Prefix the field name to select its direction. Only one sort field is accepted.
