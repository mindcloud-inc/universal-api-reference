# <img src="https://images.mindcloud.co/apps/icons/group_1781293086540.png" alt="Chatrace logo" width="28" height="28"> Chatrace: Universal API

Chatrace provides chatbot automation, contact management, pipeline, appointment, and ecommerce APIs for managing customer conversations and account resources across multiple messaging channels.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatrace/latest
- **Category:** Communication / Team Messaging
- **Actions:** 55
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chatrace.com
- **Vendor API docs:** https://docs.chatrace.com/kb/chatrace-api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Account Tags](actions/list-account-tags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/list-account-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (55)

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar record from Chatrace. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendar records from your Chatrace account. |

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product To Cart](actions/add-product-to-cart.md) | create | Adds a product to a Chatrace contact cart. |
| [Clear Contact Cart](actions/clear-contact-cart.md) | delete | Clears a contact cart in Chatrace. |
| [Get Contact Cart](actions/get-contact-cart.md) | read | Retrieves a contact cart from Chatrace. |
| [Remove Product From Cart](actions/remove-product-from-cart.md) | delete | Removes a product from a Chatrace contact cart. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product record from Chatrace. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Chatrace. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity Comment](actions/create-opportunity-comment.md) | create | Creates a new comment on a Chatrace opportunity. |
| [Delete Opportunity Comment](actions/delete-opportunity-comment.md) | delete | Deletes a comment from a Chatrace opportunity. |
| [List Opportunity Comments](actions/list-opportunity-comments.md) | read | Retrieves comments from a Chatrace opportunity. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Chatrace. |
| [Find Contacts By Custom Field](actions/find-contacts-by-custom-field.md) | read | Finds contacts in Chatrace by custom field value. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from Chatrace. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Order](actions/get-contact-order.md) | read | Retrieves an order from a Chatrace contact. |
| [Mark Order As Paid](actions/mark-order-as-paid.md) | update | Marks a Chatrace contact order as paid. |
| [Update Contact Order](actions/update-contact-order.md) | update | Updates an order for a Chatrace contact. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Stages](actions/list-pipeline-stages.md) | read | Retrieves stages from a Chatrace pipeline. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Template Link](actions/generate-template-link.md) | create |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in Chatrace. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an opportunity record from Chatrace. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity record from Chatrace. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from a Chatrace pipeline. |
| [Transfer Opportunity To Pipeline](actions/transfer-opportunity-to-pipeline.md) | update | Transfers an opportunity to another Chatrace pipeline. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in Chatrace. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Contact](actions/add-tag-to-contact.md) | create | Adds a tag to a contact in Chatrace. |
| [Create Account Custom Field](actions/create-account-custom-field.md) | create | Creates a new account custom field in Chatrace. |
| [Create Account Tag](actions/create-account-tag.md) | create | Creates a new account tag in Chatrace. |
| [Delete Account Tag](actions/delete-account-tag.md) | delete | Deletes an account tag from Chatrace. |
| [Get Account Custom Field](actions/get-account-custom-field.md) | read | Retrieves an account custom field from Chatrace. |
| [Get Account Custom Field By Name](actions/get-account-custom-field-by-name.md) | read | Finds an account custom field in Chatrace by name. |
| [Get Account Integrations](actions/get-account-integrations.md) | read | Retrieves account integrations from your Chatrace account. |
| [Get Account Tag](actions/get-account-tag.md) | read | Retrieves an account tag from Chatrace. |
| [Get Account Tag By Name](actions/get-account-tag-by-name.md) | read | Finds an account tag in Chatrace by name. |
| [Get Bot Field Value](actions/get-bot-field-value.md) | read | Retrieves a bot field value from Chatrace. |
| [Get Contact Custom Field](actions/get-contact-custom-field.md) | read | Retrieves a custom field from a Chatrace contact. |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline record from Chatrace. |
| [List Account Custom Fields](actions/list-account-custom-fields.md) | read | Retrieves account custom fields from Chatrace. |
| [List Account Flows](actions/list-account-flows.md) | read | Retrieves account flows from your Chatrace account. |
| [List Account Tags](actions/list-account-tags.md) | read | Retrieves account tags from your Chatrace account. |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read | Retrieves custom fields from a Chatrace contact. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves tags from a Chatrace contact. |
| [List Pipeline Custom Fields](actions/list-pipeline-custom-fields.md) | read | Retrieves custom fields from a Chatrace pipeline. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipeline records from your Chatrace account. |
| [Remove Bot Field Value](actions/remove-bot-field-value.md) | delete | Removes a bot field value from Chatrace. |
| [Remove Contact Custom Field](actions/remove-contact-custom-field.md) | delete | Removes a custom field from a Chatrace contact. |
| [Remove Tag From Contact](actions/remove-tag-from-contact.md) | delete | Removes a tag from a Chatrace contact. |
| [Send Content To Contact](actions/send-content-to-contact.md) | create | Sends content to a contact in Chatrace. |
| [Send File To Contact](actions/send-file-to-contact.md) | create | Sends a file to a contact in Chatrace. |
| [Send Flow To Contact](actions/send-flow-to-contact.md) | create | Sends a flow to a contact in Chatrace. |
| [Send Products To Contact](actions/send-products-to-contact.md) | create | Sends products to a contact in Chatrace. |
| [Send Text Message To Contact](actions/send-text-message-to-contact.md) | create | Sends a text message to a contact in Chatrace. |
| [Set Bot Field Value](actions/set-bot-field-value.md) | update | Updates a bot field value in Chatrace. |
| [Set Contact Custom Field](actions/set-contact-custom-field.md) | update | Updates a custom field on a Chatrace contact. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Admins](actions/list-account-admins.md) | read | Retrieves account admins from your Chatrace account. |

