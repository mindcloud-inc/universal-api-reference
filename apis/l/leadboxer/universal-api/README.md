# <img src="https://images.mindcloud.co/apps/icons/leadboxer-icon_1775156713701.png" alt="Leadboxer logo" width="28" height="28"> Leadboxer: Universal API

LeadBoxer is a lead data platform for lead identification, qualification, website visitor intelligence, and lead management across website, email, and enrichment data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadboxer/latest
- **Category:** Marketing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leadboxer.com
- **Vendor API docs:** https://developers.leadboxer.com/docs/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Custom Tracking Domain](actions/get-custom-tracking-domain.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/get-custom-tracking-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string"
  }
}'
```

## Actions (34)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Tracking Domain](actions/get-custom-tracking-domain.md) | read | Retrieves custom tracking domains for a dataset in Leadboxer. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Tracking Domain](actions/add-custom-tracking-domain.md) | create | Creates a custom tracking domain in Leadboxer and starts certificate generation. |
| [Add Dataset](actions/add-dataset.md) | create | Creates a new dataset in Leadboxer. |
| [Add User Dataset](actions/add-user-dataset.md) | create | Creates a user-dataset association in Leadboxer. |
| [Delete Custom Tracking Domain](actions/delete-custom-tracking-domain.md) | delete | Deletes a custom tracking domain from a dataset in Leadboxer. |
| [Fetch User Datasets](actions/fetch-user-datasets.md) | read | Retrieves datasets for a user in Leadboxer. |
| [Get User Datasets](actions/get-user-datasets.md) | read | Retrieves datasets for the authenticated user in Leadboxer. |
| [Remove Dataset](actions/remove-dataset.md) | delete | Deletes an existing dataset from Leadboxer. |
| [Remove User Dataset](actions/remove-user-dataset.md) | delete | Deletes a user-dataset association in Leadboxer. |
| [Update Custom Tracking Domain](actions/update-custom-tracking-domain.md) | update | Updates a custom tracking domain for a dataset in Leadboxer. |
| [Update Dataset Name](actions/update-dataset-name.md) | update | Updates an existing dataset name in Leadboxer. |
| [Update Form Tracking](actions/update-form-tracking.md) | update | Updates form tracking settings for a dataset in Leadboxer. |
| [Validate Custom Tracking Domain](actions/validate-custom-tracking-domain.md) | create | Validates a custom tracking domain in Leadboxer. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Lead Events](actions/retrieve-lead-events.md) | read | Retrieves lead events in Leadboxer by session ID. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Leads](actions/assign-leads.md) | update | Assigns a lead to a user in Leadboxer. |
| [Retrieve Lead Details](actions/retrieve-lead-details.md) | read | Retrieves lead details from Leadboxer. |
| [Retrieve Leads](actions/retrieve-leads.md) | read | Retrieves leads from Leadboxer. |
| [Retrieve Leads CSV](actions/retrieve-leads-csv.md) | read | Retrieves leads as a CSV export from Leadboxer. |
| [Update Lead Tags](actions/update-lead-tags.md) | update | Updates lead tags for a lead in Leadboxer. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Domain](actions/lookup-domain.md) | read | Finds organization details in Leadboxer by domain name. |
| [Lookup IP Address](actions/lookup-ip-address.md) | read | Finds organization details in Leadboxer by IP address. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in Leadboxer. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from Leadboxer. |
| [Get Default Segment Users](actions/get-default-segment-users.md) | read | Retrieves user IDs for a default segment in Leadboxer. |
| [Remove Default Segment](actions/remove-default-segment.md) | delete | Deletes a user's default segment in Leadboxer. |
| [Retrieve Segments](actions/retrieve-segments.md) | read | Retrieves segments from Leadboxer. |
| [Save Default Segment](actions/save-default-segment.md) | update | Updates default segment assignments for users in Leadboxer. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in Leadboxer. |
| [Update Segment User](actions/update-segment-user.md) | update | Updates segment access for a user in Leadboxer. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Lead Sessions](actions/retrieve-lead-sessions.md) | read | Retrieves lead sessions in Leadboxer by lead ID. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Associate User](actions/create-or-associate-user.md) | create | Creates a user in Leadboxer, or associates an existing one. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Leadboxer. |
| [Resend User Invitation](actions/resend-user-invitation.md) | read | Resends a user invitation in Leadboxer. |
| [Update User Name](actions/update-user-name.md) | update | Updates an existing user's name in Leadboxer. |

