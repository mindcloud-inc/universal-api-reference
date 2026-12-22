# <img src="https://images.mindcloud.co/apps/icons/h-jki0gzu-400x400_1773870405060.jpeg" alt="GatherUp logo" width="28" height="28"> GatherUp: Universal API

Request, monitor, and reply to customer reviews and feedback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gatherUp/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gatherup.com
- **Vendor API docs:** https://app.gatherup.com/api/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Businesses](actions/list-businesses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Auto Feedback Request

| Action | Operation | Description |
| --- | --- | --- |
| [Auto Feedback Requests](actions/auto-feedback-requests.md) | update | Updates auto feedback request settings in GatherUp. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business](actions/create-business.md) | create | Creates a new business in GatherUp. |
| [Deactivate Business](actions/deactivate-business.md) | update | Deactivates an existing business in GatherUp. |
| [Delete Business](actions/delete-business.md) | delete | Deletes an existing business from GatherUp. |
| [Get Business](actions/get-business.md) | read | Retrieves detailed business information from GatherUp. |
| [List Businesses](actions/list-businesses.md) | read | Retrieves a list of businesses from GatherUp. |
| [Reactivate Business](actions/reactivate-business.md) | update | Reactivates an existing business in GatherUp. |
| [Search for Business ID](actions/search-for-business-id.md) | read | Finds a business ID in GatherUp. |
| [Update Business](actions/update-business.md) | update | Updates an existing business in GatherUp. |

### Business Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Types](actions/list-business-types.md) | read | Retrieves a list of business types from GatherUp. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in GatherUp. |
| [Create Multiple Customers](actions/create-multiple-customers.md) | create | Creates multiple new customers in GatherUp. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from GatherUp. |
| [Get Customer](actions/get-customer.md) | read | Retrieves detailed customer information from GatherUp. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from GatherUp. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in GatherUp. |

### Customer Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Reply to Customer](actions/reply-to-customer.md) | create | Creates a reply to a customer in GatherUp. |

### Facebook Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [List Facebook Recommendations](actions/list-facebook-recommendations.md) | read | Retrieves Facebook recommendations received in GatherUp. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feedbacks Received](actions/get-feedbacks-received.md) | read | Retrieves received customer feedback from GatherUp. |
| [Update Customer Feedback](actions/update-customer-feedback.md) | update | Updates existing customer feedback in GatherUp. |

### Feedback History

| Action | Operation | Description |
| --- | --- | --- |
| [List Show-Hide History](actions/list-show-hide-history.md) | read | Retrieves show-hide history records from GatherUp. |

### Feedback Request

| Action | Operation | Description |
| --- | --- | --- |
| [Send Customer Feedback Request](actions/send-customer-feedback-request.md) | create | Creates a customer feedback request in GatherUp. |

### Feedback Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Feedback Responses](actions/list-feedback-responses.md) | read | Retrieves a list of feedback responses from GatherUp. |

### Google Q&a

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Q&A](actions/list-google-qa.md) | read | Retrieves Google Q&A entries from GatherUp. |

### Notification Email

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email to Receive Notifications](actions/add-email-to-receive-notifications.md) | create | Adds a notification email address in GatherUp. |
| [Remove Email from Notifications](actions/remove-email-from-notifications.md) | delete | Deletes a notification email from GatherUp. |

### Online Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Online Reviews Received](actions/list-online-reviews-received.md) | read | Retrieves a list of online reviews from GatherUp. |

### Online Review Link

| Action | Operation | Description |
| --- | --- | --- |
| [Add Online Review Link](actions/add-online-review-link.md) | create | Adds an online review link in GatherUp. |
| [List Online Review Links](actions/list-online-review-links.md) | read | Retrieves online review links from GatherUp. |
| [Update Online Review Link URL](actions/update-online-review-link-url.md) | update | Updates an online review link URL in GatherUp. |

### Online Review Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Reply to Online Review](actions/reply-to-online-review.md) | create | Creates a reply to an online review in GatherUp. |

### Survey Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Survey Answers](actions/get-customer-survey-answers.md) | read | Retrieves customer survey answers from GatherUp. |

### Survey Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Survey Results](actions/get-business-survey-results.md) | read | Retrieves business survey results from GatherUp. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in GatherUp. |
| [Deactivate User](actions/deactivate-user.md) | update | Deactivates an existing user in GatherUp. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from GatherUp. |
| [Reactivate User](actions/reactivate-user.md) | update | Reactivates an existing user in GatherUp. |
| [Set User Password](actions/set-user-password.md) | update | Updates a user password in GatherUp. |
| [Update User Information](actions/update-user-information.md) | update | Updates an existing user in GatherUp. |
| [Update User Managed Businesses](actions/update-user-managed-businesses.md) | update | Updates a user's managed businesses in GatherUp. |

