# <img src="https://images.mindcloud.co/apps/icons/fibery_1774038030948.png" alt="Fibery logo" width="28" height="28"> Fibery: Universal API

Query, manage, and automate Fibery workspaces and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fibery/latest
- **Category:** Productivity / Project Management
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fibery.io
- **Vendor API docs:** https://the.fibery.io/@public/User_Guide/Guide/Fibery-API-Overview-279

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Schema](actions/get-schema.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entity](actions/create-entity.md) | create | Creates a new entity in Fibery. |
| [Create Or Update Entities](actions/create-or-update-entities.md) | update | Creates or updates entities in Fibery. |
| [Delete Entity](actions/delete-entity.md) | delete | Deletes an existing entity from Fibery. |
| [Query Entities](actions/query-entities.md) | read | Retrieves entities from Fibery. |
| [Update Entity](actions/update-entity.md) | update | Updates an existing entity in Fibery. |

### Entity Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Add Collection Items](actions/add-collection-items.md) | update | Adds collection items to an entity in Fibery. |
| [Remove Collection Items](actions/remove-collection-items.md) | update | Removes collection items from an entity in Fibery. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in Fibery. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from Fibery. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Attach File To Entity](actions/attach-file-to-entity.md) | update | Attaches a file to an entity in Fibery. |
| [Download File](actions/download-file.md) | read | Retrieves a file from Fibery. |
| [Get Temporary Public File URLs](actions/get-temporary-public-file-urls.md) | read | Retrieves temporary public file URLs from Fibery. |
| [Upload File](actions/upload-file.md) | create | Creates a new file in Fibery. |
| [Upload File From URL](actions/upload-file-from-url.md) | create | Creates a new file in Fibery from a URL. |

### Graphql

| Action | Operation | Description |
| --- | --- | --- |
| [GraphQL Mutation](actions/graphql-mutation.md) | update | Updates data in Fibery using GraphQL. |
| [GraphQL Query](actions/graphql-query.md) | read | Retrieves query results from Fibery GraphQL. |

### Graphql Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List GraphQL Endpoints](actions/list-graphql-endpoints.md) | read | Retrieves GraphQL endpoint details from Fibery. |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schema](actions/get-schema.md) | read | Retrieves a schema from Fibery. |

### Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Type](actions/create-type.md) | create | Creates a new type in Fibery. |
| [Delete Type](actions/delete-type.md) | delete | Deletes an existing type from Fibery. |
| [Rename Type](actions/rename-type.md) | update | Updates an existing type in Fibery. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Fibery. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Fibery. |

