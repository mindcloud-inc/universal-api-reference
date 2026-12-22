# <img src="https://images.mindcloud.co/apps/icons/recruitee_1773345532292.png" alt="Recruitee ATS logo" width="28" height="28"> Recruitee ATS: Universal API

Manage candidates, offers, locations, departments, attachments, and hiring pipeline data in Recruitee ATS

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recruiteeATS/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recruitee.com
- **Vendor API docs:** https://docs.recruitee.com/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Candidate](actions/get-candidate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/get-candidate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (16)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment](actions/upload-attachment.md) | create |  |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate](actions/get-candidate.md) | read |  |
| [List Candidates](actions/list-candidates.md) | read |  |
| [Search Candidates](actions/search-candidates.md) | read |  |

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Candidate](actions/create-candidate.md) | create |  |
| [Delete Candidate](actions/delete-candidate.md) | delete |  |
| [Update Candidate](actions/update-candidate.md) | update |  |
| [Update Candidate Custom Fields](actions/update-candidate-custom-fields.md) | update |  |
| [Update Candidate CV](actions/update-candidate-cv.md) | update |  |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidate Notes](actions/list-candidate-notes.md) | read |  |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Offer](actions/get-offer.md) | read |  |
| [List Offers](actions/list-offers.md) | read |  |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offer](actions/create-offer.md) | create |  |
| [Delete Offer](actions/delete-offer.md) | delete |  |

