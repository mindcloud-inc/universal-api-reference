# <img src="https://images.mindcloud.co/apps/icons/productifyai_1776802599117.png" alt="Productify.ai logo" width="28" height="28"> Productify.ai: Universal API

Productify.ai is an API-first product data platform for transforming product images, packaging, text, and tables into structured ecommerce content, including descriptions, categorization, translations, extraction, and batch workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productifyai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.productify.ai/
- **Vendor API docs:** https://api.productify.ai/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read |  |

### Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Digitisation Batch](actions/create-digitisation-batch.md) | create |  |
| [Create Ecommerce Batch](actions/create-ecommerce-batch.md) | create |  |
| [Create Generate Batch](actions/create-generate-batch.md) | create |  |
| [Create Text Transform Batch](actions/create-text-transform-batch.md) | create |  |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Digitisation Batch Results](actions/get-digitisation-batch-results.md) | read |  |
| [Get Digitisation Batch Results With GET](actions/get-digitisation-batch-results-with-get.md) | read |  |
| [Get Ecommerce Batch Results](actions/get-ecommerce-batch-results.md) | read |  |
| [Get Generate Batch Results](actions/get-generate-batch-results.md) | read |  |
| [Get Generate Batch Results With GET](actions/get-generate-batch-results-with-get.md) | read |  |
| [Get Text Transform Batch Results](actions/get-text-transform-batch-results.md) | read |  |
| [Get Text Transform Batch Results With GET](actions/get-text-transform-batch-results-with-get.md) | read |  |

### Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Status](actions/get-batch-status.md) | read |  |

### Bonus Tier

| Action | Operation | Description |
| --- | --- | --- |
| [List Bonus Tiers](actions/list-bonus-tiers.md) | read |  |

### Extraction Result

| Action | Operation | Description |
| --- | --- | --- |
| [Perform Digitisation Extract](actions/perform-digitisation-extract.md) | create |  |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Health](actions/check-health.md) | read |  |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Languages](actions/list-supported-languages.md) | read |  |

### Operation Cost

| Action | Operation | Description |
| --- | --- | --- |
| [List Operation Costs](actions/list-operation-costs.md) | read |  |

### Product Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Categories](actions/list-product-categories.md) | read |  |

### Product Content

| Action | Operation | Description |
| --- | --- | --- |
| [Perform Ecommerce Generate](actions/perform-ecommerce-generate.md) | create |  |
| [Perform Generate](actions/perform-generate.md) | create |  |

### System Test

| Action | Operation | Description |
| --- | --- | --- |
| [Run System Test](actions/run-system-test.md) | read |  |

### Taxonomy

| Action | Operation | Description |
| --- | --- | --- |
| [List Taxonomies](actions/list-taxonomies.md) | read |  |

### Text Transform Result

| Action | Operation | Description |
| --- | --- | --- |
| [Perform Text Transform](actions/perform-text-transform.md) | create |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Details](actions/get-workspace-details.md) | read |  |

