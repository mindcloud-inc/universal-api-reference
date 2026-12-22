# <img src="https://images.mindcloud.co/apps/icons/people-db_1775734930880.png" alt="PeopleDB logo" width="28" height="28"> PeopleDB: Universal API

PeopleDB is a contact intelligence API for retrieving professional contact information by LinkedIn or GitHub identity and for validating email addresses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peopleDB/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://peopledb.co
- **Vendor API docs:** https://docs.peopledb.co

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact Info by GitHub Username](actions/get-contact-info-by-git-hub-username.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/get-contact-info-by-git-hub-username/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "githubLogin": "e.g. dhh"
  }
}'
```

## Actions (6)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Info by GitHub ID](actions/get-contact-info-by-git-hub-id.md) | read | Retrieves contact info from PeopleDB by GitHub ID. |
| [Get Contact Info by GitHub Username](actions/get-contact-info-by-git-hub-username.md) | read | Retrieves contact info from PeopleDB by GitHub username. |
| [Get Contact Info by LinkedIn ID](actions/get-contact-info-by-linked-in-id.md) | read | Retrieves contact info from PeopleDB by LinkedIn ID. |
| [Get Contact Info by LinkedIn Username](actions/get-contact-info-by-linked-in-username.md) | read | Retrieves contact info from PeopleDB by LinkedIn username. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email Address](actions/validate-email-address.md) | read | Validates an email address in PeopleDB. |
| [Validate Email Address via POST](actions/validate-email-address-post.md) | create | Validates an email address in PeopleDB via POST. |

