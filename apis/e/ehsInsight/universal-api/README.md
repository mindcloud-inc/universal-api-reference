# <img src="https://images.mindcloud.co/apps/icons/ehs-insight-icon_1782393296786.png" alt="EHS Insight logo" width="28" height="28"> EHS Insight: Universal API

EHS Insight through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ehsInsight/latest
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Attachment](actions/get-attachment.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowUid": "550e8400-e29b-41d4-a716-446655440000"
  }
}'
```

## Actions (19)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read |  |
| [Get SDS Community Attachment](actions/get-sds-community-attachment.md) | read |  |
| [Upload Attachment](actions/upload-attachment.md) | create |  |

### Business Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business Entity](actions/create-business-entity.md) | create |  |
| [Get Business Entity](actions/get-business-entity.md) | read |  |
| [List Business Entities](actions/list-business-entities.md) | read |  |
| [Update Business Entity](actions/update-business-entity.md) | update |  |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Entities](actions/list-entities.md) | read |  |
| [Get Entity Schema](actions/new-action1.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Entity](actions/add-entity.md) | create |  |
| [Get Single Item](actions/get-single-item.md) | read |  |
| [List Entity Items](actions/list-entity-items.md) | read |  |
| [Update Entity](actions/update-entity.md) | update |  |

### User Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Contact](actions/create-user-contact.md) | create |  |
| [Delete User Contact](actions/delete-user-contact.md) | delete |  |
| [Get User Contact](actions/get-user-contact.md) | read |  |
| [List User Contacts with Parameters](actions/list-user-contacts-with-parameters.md) | read |  |
| [Update User Contact Complete Record](actions/update-user-contact-complete-record.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read |  |

