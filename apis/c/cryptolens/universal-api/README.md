# <img src="https://images.mindcloud.co/apps/icons/cryptolens_1774558470520.png" alt="Cryptolens logo" width="28" height="28"> Cryptolens: Universal API

Use the Devolens/Cryptolens Web API 3 to manage software licensing products, license keys, customers, users, resellers, messages, data objects, subscriptions, analytics, and license templates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cryptolens/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 55
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://devolens.com
- **Vendor API docs:** https://app.cryptolens.io/docs/api/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (55)

### Auth

| Action | Operation | Description |
| --- | --- | --- |
| [Key Lock](actions/key-lock.md) | update | Locks an access token to a license key in Cryptolens. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer](actions/add-customer.md) | create | Creates a new customer in Cryptolens. |
| [Edit Customer](actions/edit-customer.md) | update | Updates an existing customer in Cryptolens. |
| [Get Customer Licenses](actions/get-customer-licenses.md) | read | Retrieves license keys for a customer from Cryptolens. |
| [Get Customers](actions/get-customers.md) | read | Retrieves customers from Cryptolens. |
| [Remove Customer](actions/remove-customer.md) | delete | Deletes an existing customer from Cryptolens. |

### Data Object

| Action | Operation | Description |
| --- | --- | --- |
| [Add Data Object](actions/add-data-object.md) | create | Creates a new data object in Cryptolens. |
| [Decrement Int Value](actions/decrement-int-value.md) | update | Decrements a data object integer value in Cryptolens. |
| [Increment Int Value](actions/increment-int-value.md) | update | Increments a data object integer value in Cryptolens. |
| [List Data Objects](actions/list-data-objects.md) | read | Retrieves data objects from Cryptolens. |
| [Remove Data Object](actions/remove-data-object.md) | delete | Deletes an existing data object from Cryptolens. |
| [Set Int Value](actions/set-int-value.md) | update | Updates a data object integer value in Cryptolens. |
| [Set String Value](actions/set-string-value.md) | update | Updates a data object string value in Cryptolens. |
| [Upload Values](actions/upload-values.md) | update | Uploads log values to data objects in Cryptolens. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events](actions/get-events.md) | read | Retrieves analytics events from Cryptolens. |
| [Register Event](actions/register-event.md) | create | Creates an analytics event in Cryptolens. |

### License Key

| Action | Operation | Description |
| --- | --- | --- |
| [Activate](actions/activate.md) | update | Activates a license key in Cryptolens. |
| [Add Feature](actions/add-feature.md) | create | Adds a feature to a license key in Cryptolens. |
| [Block Key](actions/block-key.md) | update | Blocks a license key in Cryptolens. |
| [Change Customer](actions/change-customer.md) | update | Updates the customer on a license in Cryptolens. |
| [Change Notes](actions/change-notes.md) | update | Updates notes on a license key in Cryptolens. |
| [Change Reseller](actions/change-reseller.md) | update | Updates the reseller on a license in Cryptolens. |
| [Create Key](actions/create-key.md) | create | Creates a new license key in Cryptolens. |
| [Create Key From Template](actions/create-key-from-template.md) | create | Creates a license key from a template in Cryptolens. |
| [Create Trial Key](actions/create-trial-key.md) | create | Creates a new trial key in Cryptolens. |
| [Deactivate](actions/deactivate.md) | update | Deactivates a license key in Cryptolens. |
| [Extend License](actions/extend-license.md) | update | Extends a license in Cryptolens. |
| [Get Key](actions/get-key.md) | read | Retrieves a license key from Cryptolens. |
| [Get Keys](actions/get-keys.md) | read | Retrieves license keys for a product from Cryptolens. |
| [Machine Lock Limit](actions/machine-lock-limit.md) | update | Updates a license key machine lock limit in Cryptolens. |
| [Remove Feature](actions/remove-feature.md) | delete | Deletes a feature from a license key in Cryptolens. |
| [Trial Activation](actions/trial-activation.md) | update | Enables trial activation on a license in Cryptolens. |
| [Unblock Key](actions/unblock-key.md) | update | Unblocks a license key in Cryptolens. |

### License Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get License Templates](actions/get-license-templates.md) | read | Retrieves license templates from Cryptolens. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in Cryptolens. |
| [Get Messages](actions/get-messages.md) | read | Retrieves messages from Cryptolens. |
| [Remove Message](actions/remove-message.md) | delete | Deletes an existing message from Cryptolens. |

### Object Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Object Log](actions/get-object-log.md) | read | Retrieves object logs from Cryptolens. |

### Payment Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a payment form session in Cryptolens. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Cryptolens. |

### Reseller

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reseller](actions/add-reseller.md) | create | Creates a new reseller in Cryptolens. |
| [Edit Reseller](actions/edit-reseller.md) | update | Updates an existing reseller in Cryptolens. |
| [Get Reseller Customers](actions/get-reseller-customers.md) | read | Retrieves customers for a reseller from Cryptolens. |
| [Get Resellers](actions/get-resellers.md) | read | Retrieves resellers from Cryptolens. |
| [Remove Reseller](actions/remove-reseller.md) | delete | Deletes an existing reseller from Cryptolens. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Record Usage](actions/record-usage.md) | update | Records subscription usage in Cryptolens. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Associate](actions/associate.md) | update | Associates a user with a customer in Cryptolens. |
| [Change Password](actions/change-password.md) | update | Updates a user password in Cryptolens. |
| [Dissociate](actions/dissociate.md) | update | Dissociates a user from a customer in Cryptolens. |
| [Get Users](actions/get-users.md) | read | Retrieves users from Cryptolens. |
| [Login](actions/login.md) | create | Logs a user in to Cryptolens. |
| [Register](actions/register.md) | create | Creates a new user in Cryptolens. |
| [Remove User](actions/remove-user.md) | delete | Deletes an existing user from Cryptolens. |
| [Reset Password Token](actions/reset-password-token.md) | create | Creates a password reset token in Cryptolens. |

### Web Api Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web API Log](actions/get-web-api-log.md) | read | Retrieves Web API logs from Cryptolens. |

