# <img src="https://images.mindcloud.co/apps/icons/paperform_1773164887136.png" alt="Paperform logo" width="28" height="28"> Paperform: Universal API

Create forms, collect submissions, and manage bookings and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paperform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://paperform.co
- **Vendor API docs:** https://paperform.readme.io/reference/getting-started-1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Coupon](actions/get-form-coupon.md) | read | Retrieves a coupon from a Paperform form. |
| [List Form Coupons](actions/list-form-coupons.md) | read | Retrieves coupons from a Paperform form. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Field](actions/get-form-field.md) | read | Retrieves a field from a Paperform form. |
| [List Form Fields](actions/list-form-fields.md) | read | Retrieves fields from a Paperform form. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Paperform. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Paperform. |

### Partial Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Partial Submission](actions/get-form-partial-submission.md) | read | Retrieves a partial submission from a Paperform form. |
| [Get Partial Submission](actions/get-partial-submission.md) | read | Retrieves a partial submission from Paperform. |
| [List Form Partial Submissions](actions/list-form-partial-submissions.md) | read | Retrieves partial submissions from a Paperform form. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Product](actions/get-form-product.md) | read | Retrieves a product from a Paperform form. |
| [List Form Products](actions/list-form-products.md) | read | Retrieves products from a Paperform form. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Submission](actions/get-form-submission.md) | read | Retrieves a submission from a Paperform form. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a submission from Paperform. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves submissions from a Paperform form. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Webhooks](actions/list-form-webhooks.md) | read | Retrieves webhooks from a Paperform form. |

