# <img src="https://images.mindcloud.co/apps/icons/simplesat_1773954509079.png" alt="Simplesat logo" width="28" height="28"> Simplesat: Universal API

Collect, send, and analyze customer feedback surveys

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simplesat/latest
- **Category:** Support / Customer Success
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simplesat.io
- **Vendor API docs:** https://developer.simplesat.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (17)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Answer](actions/get-answer.md) | read | Retrieves an answer from Simplesat. |
| [Search Answers](actions/search-answers.md) | read | Searches answers in Simplesat. |
| [Update Answer](actions/update-answer.md) | update | Updates an existing answer in Simplesat. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upsert Customers](actions/bulk-upsert-customers.md) | create | Creates or updates multiple customers in Simplesat. |
| [Create or Update Customer](actions/create-or-update-customer.md) | create | Creates or updates a customer in Simplesat. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Simplesat. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Simplesat. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Simplesat. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Questions](actions/list-questions.md) | read | Retrieves questions from Simplesat. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Response](actions/create-or-update-response.md) | create | Creates or updates a response in Simplesat. |
| [Get Response](actions/get-response.md) | read | Retrieves a response from Simplesat. |
| [Search Responses](actions/search-responses.md) | read | Searches responses in Simplesat. |
| [Update Response](actions/update-response.md) | update | Updates an existing response in Simplesat. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from Simplesat. |

### Survey Email Result

| Action | Operation | Description |
| --- | --- | --- |
| [Send Survey by Email](actions/send-survey-by-email.md) | create | Sends a survey by email from Simplesat. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Team Member](actions/create-or-update-team-member.md) | create | Creates or updates a team member in Simplesat. |
| [Get Team Member](actions/get-team-member.md) | read | Retrieves a team member from Simplesat. |

