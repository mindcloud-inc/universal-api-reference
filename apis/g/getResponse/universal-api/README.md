# <img src="https://images.mindcloud.co/apps/icons/get-response_1773081409518.png" alt="GetResponse logo" width="28" height="28"> GetResponse: Universal API

GetResponse: Manage contacts, campaigns, newsletters, and marketing automation workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/getResponse/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getresponse.com
- **Vendor API docs:** https://apireference.getresponse.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getResponse/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your current GetResponse account details. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read | Retrieves a list of addresses from GetResponse. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from GetResponse. |

### Campaignstatistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Statistics Balance](actions/get-campaign-statistics-balance.md) | read | Retrieves balance statistics for GetResponse campaigns. |
| [Get Campaign Statistics List Size](actions/get-campaign-statistics-list-size.md) | read | Retrieves list size statistics for GetResponse campaigns. |
| [Get Campaign Statistics Locations](actions/get-campaign-statistics-locations.md) | read | Retrieves subscriber location statistics for GetResponse campaigns. |
| [Get Campaign Statistics Origins](actions/get-campaign-statistics-origins.md) | read | Retrieves subscriber origin statistics for GetResponse campaigns. |
| [Get Campaign Statistics Removals](actions/get-campaign-statistics-removals.md) | read | Retrieves removal statistics for GetResponse campaigns. |
| [Get Campaign Statistics Subscriptions](actions/get-campaign-statistics-subscriptions.md) | read | Retrieves subscription counts and origins for GetResponse campaigns. |
| [Get Campaign Statistics Summary](actions/get-campaign-statistics-summary.md) | read | Retrieves summary statistics for selected GetResponse campaigns. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in GetResponse. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact by ID from GetResponse. |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact details by ID from GetResponse. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from GetResponse. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in GetResponse. |

### Customfield

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves a list of custom fields from GetResponse. |

### Facebookpixel

| Action | Operation | Description |
| --- | --- | --- |
| [List Facebook Pixels](actions/list-facebook-pixels.md) | read | Retrieves a list of Facebook pixels from GetResponse. |

### Fromfield

| Action | Operation | Description |
| --- | --- | --- |
| [List From Fields](actions/list-from-fields.md) | read | Retrieves From addresses from GetResponse. |

### Industry

| Action | Operation | Description |
| --- | --- | --- |
| [List Industries](actions/list-industries.md) | read | Retrieves available industry tags from GetResponse. |

### Loginhistory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Login History](actions/get-account-login-history.md) | read | Retrieves login history for your GetResponse account. |

### Newsletter

| Action | Operation | Description |
| --- | --- | --- |
| [List Newsletters](actions/list-newsletters.md) | read | Retrieves a list of newsletters from GetResponse. |

### Newsletterstatistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Newsletter Statistics](actions/get-newsletter-statistics.md) | read | Retrieves total newsletter statistics from GetResponse. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in a GetResponse shop. |
| [Create Shop](actions/create-shop.md) | create | Creates a new shop in GetResponse. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from a GetResponse shop. |
| [Delete Shop](actions/delete-shop.md) | delete | Deletes an existing shop from GetResponse. |
| [Get Product](actions/get-product.md) | read | Retrieves a product by ID from a GetResponse shop. |
| [Get Shop](actions/get-shop.md) | read | Retrieves a shop by ID from GetResponse. |
| [List Products](actions/list-products.md) | read | Retrieves products from a GetResponse shop. |
| [List Shops](actions/list-shops.md) | read | Retrieves a list of shops from GetResponse. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in a GetResponse shop. |
| [Update Shop](actions/update-shop.md) | update | Updates an existing shop in GetResponse. |
| [Upsert Product Categories](actions/upsert-product-categories.md) | update | Creates or updates product categories for a GetResponse shop product. |
| [Upsert Product Meta Fields](actions/upsert-product-meta-fields.md) | update | Creates or updates product meta fields for a GetResponse shop product. |

### Searchcontact

| Action | Operation | Description |
| --- | --- | --- |
| [List Search Contacts](actions/list-search-contacts.md) | read | Retrieves saved search contact lists from GetResponse. |

### Sendinglimit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sending Limits](actions/get-sending-limits.md) | read | Retrieves current sending limits from GetResponse. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from GetResponse. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Timezones](actions/list-timezones.md) | read | Retrieves the list of available GetResponse timezones. |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking Snippets](actions/get-tracking-snippets.md) | read | Retrieves tracking code snippets from GetResponse. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [List Websites](actions/list-websites.md) | read | Retrieves a list of websites from GetResponse. |

