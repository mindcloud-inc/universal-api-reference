# <img src="https://images.mindcloud.co/apps/icons/hygraph_1776179987840.png" alt="Hygraph logo" width="28" height="28"> Hygraph: Universal API

Hygraph is a headless CMS for creating, managing, and delivering structured content through GraphQL APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hygraph/latest
- **Category:** Website & App Building / CMS
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hygraph.com
- **Vendor API docs:** https://hygraph.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Introspect Schema](actions/introspect-schema.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/introspect-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset From Remote URL](actions/create-asset-from-remote-url.md) | create | Creates a new asset from a remote URL in Hygraph. |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an existing asset from Hygraph. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from Hygraph. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Hygraph. |
| [Publish Asset](actions/publish-asset.md) | update | Publishes an asset to content stages in Hygraph. |
| [Unpublish Asset](actions/unpublish-asset.md) | update | Unpublishes an asset from content stages in Hygraph. |
| [Update Asset Remote URL](actions/update-asset-remote-url.md) | update | Updates an existing asset from a remote URL in Hygraph. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Execute GraphQL Mutation](actions/execute-graphql-mutation.md) | create | Executes a GraphQL mutation in Hygraph. |
| [Execute GraphQL Query](actions/execute-graphql-query.md) | read | Executes a GraphQL query in Hygraph. |
| [Introspect Schema](actions/introspect-schema.md) | read | Retrieves GraphQL schema details from Hygraph. |

