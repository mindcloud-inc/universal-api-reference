# <img src="https://images.mindcloud.co/apps/icons/favicon-netlicensing-io-48x48-1_1777383029857.png" alt="NetLicensing logo" width="28" height="28"> NetLicensing: Universal API

NetLicensing is a license management and software monetization platform for managing products, licensees, licenses, tokens, transactions, bundles, and related licensing resources through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netLicensing/latest
- **Category:** Commerce
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://netlicensing.io
- **Vendor API docs:** https://netlicensing.io/wiki/restful-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bundle](actions/create-bundle.md) | create | Creates a new bundle in NetLicensing. |
| [Delete Bundle](actions/delete-bundle.md) | delete | Deletes an existing bundle from NetLicensing. |
| [Get Bundle](actions/get-bundle.md) | read | Retrieves a bundle from NetLicensing. |
| [List Bundles](actions/list-bundles.md) | read | Finds bundles in NetLicensing by filter criteria. |
| [Update Bundle](actions/update-bundle.md) | update | Updates an existing bundle in NetLicensing. |

### Bundle Obtainment

| Action | Operation | Description |
| --- | --- | --- |
| [Obtain Bundle](actions/obtain-bundle.md) | create | Creates licenses from a bundle in NetLicensing. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read |  |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read |  |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [Create License](actions/create-license.md) | create | Creates a new license in NetLicensing. |
| [Delete License](actions/delete-license.md) | delete | Deletes an existing license from NetLicensing. |
| [Get License](actions/get-license.md) | read | Retrieves a license from NetLicensing. |
| [List Licenses](actions/list-licenses.md) | read | Finds licenses in NetLicensing by filter criteria. |
| [Update License](actions/update-license.md) | update | Updates an existing license in NetLicensing. |

### License Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get License Template](actions/get-license-template.md) | read | Retrieves a license template from NetLicensing. |
| [List License Templates](actions/list-license-templates.md) | read | Finds license templates in NetLicensing by filter criteria. |

### License Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Licenses](actions/transfer-licenses.md) | update | Transfers licenses between licensees in NetLicensing. |

### License Type

| Action | Operation | Description |
| --- | --- | --- |
| [List License Types](actions/list-license-types.md) | read | Retrieves license types from NetLicensing. |

### Licensee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Licensee](actions/create-licensee.md) | create | Creates a new licensee in NetLicensing. |
| [Delete Licensee](actions/delete-licensee.md) | delete | Deletes an existing licensee from NetLicensing. |
| [Get Licensee](actions/get-licensee.md) | read | Retrieves a licensee from NetLicensing. |
| [List Licensees](actions/list-licensees.md) | read | Finds licensees in NetLicensing by filter criteria. |
| [Update Licensee](actions/update-licensee.md) | update | Updates an existing licensee in NetLicensing. |

### Licensee Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Licensee](actions/validate-licensee.md) | read | Retrieves license validation results from NetLicensing. |

### Licensing Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Licensing Models](actions/list-licensing-models.md) | read | Retrieves licensing models from NetLicensing. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from NetLicensing. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Finds payment methods in NetLicensing by filter criteria. |
| [Update Payment Method](actions/update-payment-method.md) | update | Updates an existing payment method in NetLicensing. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in NetLicensing. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from NetLicensing. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from NetLicensing. |
| [List Products](actions/list-products.md) | read | Finds products in NetLicensing by filter criteria. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in NetLicensing. |

### Product Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Module](actions/get-product-module.md) | read | Retrieves a product module from NetLicensing. |
| [List Product Modules](actions/list-product-modules.md) | read | Finds product modules in NetLicensing by filter criteria. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create | Creates a new token in NetLicensing. |
| [Delete Token](actions/delete-token.md) | delete | Deletes an existing token from NetLicensing. |
| [Get Token](actions/get-token.md) | read | Retrieves a token from NetLicensing. |
| [List Tokens](actions/list-tokens.md) | read | Finds tokens in NetLicensing by filter criteria. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a new transaction in NetLicensing. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from NetLicensing. |
| [List Transactions](actions/list-transactions.md) | read | Finds transactions in NetLicensing by filter criteria. |
| [Update Transaction](actions/update-transaction.md) | update | Updates an existing transaction in NetLicensing. |

