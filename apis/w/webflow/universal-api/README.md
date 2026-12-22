# <img src="https://images.mindcloud.co/apps/icons/webflow_1772739950672.png" alt="Webflow logo" width="28" height="28"> Webflow: Universal API

Design websites, manage CMS content, publish pages, and optimize SEO.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webflow/latest
- **Category:** Website & App Building / CMS
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webflow.com
- **Vendor API docs:** https://developers.webflow.com/data/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Webflow. |
| [Get Collection Details](actions/get-collection-details.md) | read | Retrieves details for a collection from Webflow. |
| [List Collections](actions/list-collections.md) | read | Retrieves a list of collections from Webflow. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Component Content](actions/get-component-content.md) | read | Retrieves content for a component from Webflow. |
| [Get Component Properties](actions/get-component-properties.md) | read | Retrieves properties for a component from Webflow. |
| [List Components](actions/list-components.md) | read | Retrieves a list of components from Webflow. |
| [Update Component Content](actions/update-component-content.md) | update | Updates content for a component in Webflow. |
| [Update Component Properties](actions/update-component-properties.md) | update | Updates properties for a component in Webflow. |

### Custom Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Domains](actions/list-custom-domains.md) | read | Retrieves custom domains for a site from Webflow. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Items](actions/create-items.md) | create | Creates staged collection items in Webflow. |
| [Get Item](actions/get-item.md) | read | Retrieves a staged collection item from Webflow. |
| [List Items](actions/list-items.md) | read | Retrieves staged collection items from Webflow. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Content](actions/get-page-content.md) | read | Retrieves static page content from Webflow. |
| [Get Page Metadata](actions/get-page-metadata.md) | read | Retrieves metadata for a page from Webflow. |
| [List Pages](actions/list-pages.md) | read | Retrieves a list of pages from Webflow. |
| [Update Page Content](actions/update-page-content.md) | update | Updates static page content in Webflow. |
| [Update Page Metadata](actions/update-page-metadata.md) | update | Updates metadata for a page in Webflow. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Webflow. |
| [List Sites](actions/list-sites.md) | read | Retrieves a list of sites from Webflow. |
| [Publish Site](actions/publish-site.md) | update | Publishes a site in Webflow. |

