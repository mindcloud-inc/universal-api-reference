# <img src="https://images.mindcloud.co/apps/icons/kontentai_1776884920748.png" alt="Kontent.ai logo" width="28" height="28"> Kontent.ai: Universal API

Manage and retrieve Kontent.ai content, assets, collections, languages, taxonomies, content type snippets, custom apps, and Delivery API resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kontentai/latest
- **Category:** Website & App Building / CMS
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kontent.ai/
- **Vendor API docs:** https://kontent.ai/learn/docs/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List management languages](actions/list-management-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/list-management-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List custom apps](actions/list-custom-apps.md) | read | Retrieves custom apps from your Kontent.ai environment. |
| [Retrieve custom app](actions/retrieve-custom-app.md) | read | Retrieves a custom app from Kontent.ai. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Add management asset](actions/add-management-asset.md) | create | Creates a new asset in Kontent.ai. |
| [Delete management asset](actions/delete-management-asset.md) | delete | Deletes an asset from your Kontent.ai environment. |
| [List management assets](actions/list-management-assets.md) | read | Retrieves assets from your Kontent.ai environment. |
| [Retrieve management asset](actions/retrieve-management-asset.md) | read | Retrieves an asset from your Kontent.ai environment. |
| [Upsert management asset](actions/upsert-management-asset.md) | update | Upserts an asset in Kontent.ai by external ID. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Add management taxonomy group](actions/add-management-taxonomy-group.md) | create | Creates a new taxonomy group in Kontent.ai. |
| [Delete management taxonomy group](actions/delete-management-taxonomy-group.md) | delete | Deletes a taxonomy group from Kontent.ai. |
| [List management taxonomy groups](actions/list-management-taxonomy-groups.md) | read | Retrieves taxonomy groups from your Kontent.ai environment. |
| [Modify management taxonomy group](actions/modify-management-taxonomy-group.md) | update | Modifies a taxonomy group in Kontent.ai. |
| [Retrieve management taxonomy group](actions/retrieve-management-taxonomy-group.md) | read | Retrieves a taxonomy group from Kontent.ai. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List management collections](actions/list-management-collections.md) | read | Retrieves collections from your Kontent.ai environment. |
| [Modify management collections](actions/modify-management-collections.md) | update | Modifies collections in your Kontent.ai environment. |

### Content Item

| Action | Operation | Description |
| --- | --- | --- |
| [Enumerate content items](actions/enumerate-content-items.md) | read | Enumerates all content items from Kontent.ai. |
| [List content items](actions/list-content-items.md) | read | Retrieves content items from your Kontent.ai environment. |
| [List items referencing asset](actions/list-items-referencing-asset.md) | read | Retrieves items referencing an asset in Kontent.ai. |
| [List items referencing item](actions/list-items-referencing-item.md) | read | Retrieves items referencing a content item in Kontent.ai. |
| [Retrieve content item](actions/retrieve-content-item.md) | read | Retrieves a content item from Kontent.ai by codename. |

### Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [List content types](actions/list-content-types.md) | read | Retrieves content types from your Kontent.ai environment. |
| [Retrieve content type](actions/retrieve-content-type.md) | read | Retrieves a content type from Kontent.ai. |

### Content Type Element

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve content type element](actions/retrieve-content-type-element.md) | read | Retrieves a content type element from Kontent.ai. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add content type snippet](actions/add-content-type-snippet.md) | create | Creates a new content type snippet in Kontent.ai. |
| [Delete content type snippet](actions/delete-content-type-snippet.md) | delete | Deletes a content type snippet from Kontent.ai. |
| [List content type snippets](actions/list-content-type-snippets.md) | read | Retrieves content type snippets from Kontent.ai. |
| [Modify content type snippet](actions/modify-content-type-snippet.md) | update | Modifies a content type snippet in Kontent.ai. |
| [Retrieve content type snippet](actions/retrieve-content-type-snippet.md) | read | Retrieves a content type snippet from Kontent.ai. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload management asset file](actions/upload-management-asset-file.md) | create | Uploads an asset file to Kontent.ai. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Add management content item](actions/add-management-content-item.md) | create | Creates a new content item in Kontent.ai. |
| [Delete management content item](actions/delete-management-content-item.md) | delete | Deletes a content item from Kontent.ai. |
| [List management content items](actions/list-management-content-items.md) | read | Retrieves content items from your Kontent.ai environment. |
| [Retrieve management content item](actions/retrieve-management-content-item.md) | read | Retrieves a content item from Kontent.ai. |
| [Upsert management content item](actions/upsert-management-content-item.md) | update | Upserts a content item in Kontent.ai. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List languages](actions/list-languages.md) | read | Retrieves languages from your Kontent.ai environment. |

### Taxonomy Group

| Action | Operation | Description |
| --- | --- | --- |
| [List taxonomy groups](actions/list-taxonomy-groups.md) | read | Retrieves taxonomy groups from your Kontent.ai environment. |
| [Retrieve taxonomy group](actions/retrieve-taxonomy-group.md) | read | Retrieves a taxonomy group from Kontent.ai. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add management language](actions/add-management-language.md) | create | Creates a new language in Kontent.ai. |
| [List management languages](actions/list-management-languages.md) | read | Retrieves languages from your Kontent.ai environment. |
| [Modify management language](actions/modify-management-language.md) | update | Modifies a language in your Kontent.ai environment. |
| [Retrieve management language](actions/retrieve-management-language.md) | read | Retrieves a language from your Kontent.ai environment. |

