# <img src="https://images.mindcloud.co/apps/icons/images-1_1775140318335.png" alt="Flotiq logo" width="28" height="28"> Flotiq: Universal API

Manage content types, content objects, media, search, and GraphQL access in Flotiq headless CMS.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flotiq/latest
- **Category:** Website & App Building / CMS
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flotiq.com/
- **Vendor API docs:** https://flotiq.com/docs/API/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Auth Context](actions/get-auth-context.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flotiq/actions/get-auth-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Auth Context

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Context](actions/get-auth-context.md) | read | Retrieves your current Flotiq authentication context. |

### Content Object

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Content Object](actions/archive-content-object.md) | update | Archives a content object in Flotiq. |
| [Batch Archive Content Objects](actions/batch-archive-content-objects.md) | update | Archives multiple content objects in Flotiq. |
| [Batch Create Content Objects](actions/batch-create-content-objects.md) | create | Creates multiple content objects in Flotiq. |
| [Batch Delete Content Objects](actions/batch-delete-content-objects.md) | delete | Deletes multiple content objects from Flotiq. |
| [Batch Patch Content Objects](actions/batch-patch-content-objects.md) | update | Updates multiple content objects in Flotiq. |
| [Batch Publish Content Objects](actions/batch-publish-content-objects.md) | update | Publishes multiple content objects in Flotiq. |
| [Batch Unpublish Content Objects](actions/batch-unpublish-content-objects.md) | update | Unpublishes multiple content objects in Flotiq. |
| [Create Content Object](actions/create-content-object.md) | create | Creates a new content object in Flotiq. |
| [Delete Content Object](actions/delete-content-object.md) | delete | Deletes an existing content object from Flotiq. |
| [Get Content Object](actions/get-content-object.md) | read | Retrieves a content object from Flotiq. |
| [List Content Objects](actions/list-content-objects.md) | read | Retrieves content objects for a Flotiq content type. |
| [List Removed Content Objects](actions/list-removed-content-objects.md) | read | Retrieves removed content objects from Flotiq. |
| [Patch Content Object](actions/patch-content-object.md) | update | Updates part of a content object in Flotiq. |
| [Publish Content Object](actions/publish-content-object.md) | update | Publishes a content object in Flotiq. |
| [Unpublish Content Object](actions/unpublish-content-object.md) | update | Unpublishes a content object in Flotiq. |
| [Update Content Object](actions/update-content-object.md) | update | Updates an existing content object in Flotiq. |

### Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Content Type](actions/create-content-type.md) | create | Creates a new content type in Flotiq. |
| [Delete Content Type](actions/delete-content-type.md) | delete | Deletes an existing content type from Flotiq. |
| [Get Content Type](actions/get-content-type.md) | read | Retrieves a content type from your Flotiq project. |
| [List Content Types](actions/list-content-types.md) | read | Retrieves content types from your Flotiq project. |
| [Update Content Type](actions/update-content-type.md) | update | Updates an existing content type in Flotiq. |

### Graphql Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GraphQL Query](actions/run-graphql-query.md) | read | Runs a GraphQL query against Flotiq. |

### Graphql Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get GraphQL Schema](actions/get-graphql-schema.md) | read | Retrieves the GraphQL schema from Flotiq. |

### Media Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Image](actions/get-media-image.md) | read | Retrieves a transformed media image from Flotiq. |

### Media Object

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Media Objects](actions/batch-delete-media-objects.md) | delete | Deletes multiple media objects from Flotiq. |
| [Batch Patch Media Objects](actions/batch-patch-media-objects.md) | update | Updates multiple media objects in Flotiq. |
| [Delete Media Object](actions/delete-media-object.md) | delete | Deletes an existing media object from Flotiq. |
| [Get Media Object](actions/get-media-object.md) | read | Retrieves a media object from Flotiq. |
| [List Media Objects](actions/list-media-objects.md) | read | Retrieves media objects from your Flotiq project. |
| [List Removed Media Objects](actions/list-removed-media-objects.md) | read | Retrieves removed media objects from Flotiq. |
| [Patch Media Object](actions/patch-media-object.md) | update | Updates part of a media object in Flotiq. |
| [Update Media Object](actions/update-media-object.md) | update | Updates an existing media object in Flotiq. |

### Media Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Media](actions/upload-media.md) | create | Uploads a media file to Flotiq. |

### Media Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Version](actions/get-media-version.md) | read | Retrieves a media object version from Flotiq. |
| [List Media Versions](actions/list-media-versions.md) | read | Retrieves versions for a media object in Flotiq. |

### Openapi Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get OpenAPI Schema](actions/get-openapi-schema.md) | read | Retrieves the OpenAPI schema from Flotiq. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Content](actions/search-content.md) | read | Searches content objects across your Flotiq project. |

