# Tecsys: Native API Reference

A consolidated summary of Tecsys's API configuration and 4 documented operations.

- **API base URL:** `https://prosol-test.npr.app.tecsys.cloud:443`

## Authentication

### Username and Password

Tecsys DMS credentials supplied in the request envelope.

### Credentials

- **Username:** `userName` · required
- **Password:** `password` · required

## API conventions

Request bodies use XML.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `text/xml; charset=utf-8` |

Responses from this API use plain text.

## Pagination

Use `maxRows` in the request body to set the page size.

## Endpoints (4 documented)

| Operation | Method & path |
| --- | --- |
| [Create or Update Staging Order](actions/create-or-update-staging-order.md) | `POST /itopia/ws/DmsWebService` |
| [Create Staging Order](actions/new-action1.md) | `POST /itopia/ws/DmsWebService` |
| [Search Customers](actions/search-customers.md) | `POST /itopia/ws/DmsWebService` |
| [Search Items](actions/search-items.md) | `POST /itopia/ws/DmsWebService` |
