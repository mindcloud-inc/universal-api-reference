# <img src="https://images.mindcloud.co/apps/icons/favicon-netlicensing-io-48x48_1776344631857.png" alt="Labs64 NetLicensing logo" width="28" height="28"> Labs64 NetLicensing: Universal API

Access the official Labs64 NetLicensing REST API for products, product modules, license templates, licensees, licenses, bundles, transactions, tokens, payment methods, and utility metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/labs64NetLicensing/latest
- **Category:** Commerce
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://netlicensing.io
- **Vendor API docs:** https://netlicensing.io/wiki/restful-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Licensees](actions/list-licensees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labs64NetLicensing/actions/list-licensees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bundle](actions/create-bundle.md) | create |  |
| [Delete Bundle](actions/delete-bundle.md) | delete |  |
| [Get Bundle](actions/get-bundle.md) | read |  |
| [List Bundles](actions/list-bundles.md) | read |  |
| [Obtain Bundle](actions/obtain-bundle.md) | create |  |
| [Update Bundle](actions/update-bundle.md) | update |  |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [Create License](actions/create-license.md) | create |  |
| [Delete License](actions/delete-license.md) | delete |  |
| [Get License](actions/get-license.md) | read |  |
| [List Licenses](actions/list-licenses.md) | read |  |
| [Update License](actions/update-license.md) | update |  |

### License Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create License Template](actions/create-license-template.md) | create |  |
| [Delete License Template](actions/delete-license-template.md) | delete |  |
| [Get License Template](actions/get-license-template.md) | read |  |
| [List License Templates](actions/list-license-templates.md) | read |  |
| [Update License Template](actions/update-license-template.md) | update |  |

### License Type

| Action | Operation | Description |
| --- | --- | --- |
| [List License Types](actions/list-license-types.md) | read |  |

### Licensee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Licensee](actions/create-licensee.md) | create |  |
| [Delete Licensee](actions/delete-licensee.md) | delete |  |
| [Get Licensee](actions/get-licensee.md) | read |  |
| [List Licensees](actions/list-licensees.md) | read |  |
| [Transfer Licenses](actions/transfer-licenses.md) | update |  |
| [Update Licensee](actions/update-licensee.md) | update |  |
| [Validate Licensee](actions/validate-licensee.md) | read |  |

### Licensing Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Licensing Models](actions/list-licensing-models.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Product Module

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Module](actions/create-product-module.md) | create |  |
| [Delete Product Module](actions/delete-product-module.md) | delete |  |
| [Get Product Module](actions/get-product-module.md) | read |  |
| [List Product Modules](actions/list-product-modules.md) | read |  |
| [Update Product Module](actions/update-product-module.md) | update |  |

