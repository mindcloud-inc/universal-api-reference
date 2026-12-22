# <img src="https://images.mindcloud.co/apps/icons/oneall-icon_1775571949500.png" alt="OneAll logo" width="28" height="28"> OneAll: Universal API

OneAll is a customer identity and social login platform. Use this app to manage users, identities, connections, cloud storage records, SSO sessions, sharing resources, and other documented OneAll API resources through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneAll/latest
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.oneall.com
- **Vendor API docs:** https://docs.oneall.com/api/resources/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneAll/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Import Access Token](actions/import-access-token.md) | update | Imports a user from a social access token in OneAll. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a LoudVoice comment in OneAll. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a LoudVoice comment from OneAll. |
| [Get Comment](actions/get-comment.md) | read | Retrieves LoudVoice comment details from OneAll. |
| [List Comments](actions/list-comments.md) | read | Retrieves all LoudVoice comments from OneAll. |
| [Read Discussion Comments](actions/read-discussion-comments.md) | read | Retrieves comments for a LoudVoice discussion from OneAll. |
| [Update Comment](actions/update-comment.md) | update | Updates a LoudVoice comment in OneAll. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read | Retrieves social connection details from OneAll. |
| [List Connections](actions/list-connections.md) | read | Retrieves all social connections from OneAll. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Read Identity Contacts](actions/read-identity-contacts.md) | read | Retrieves an identity's social contacts from OneAll. |
| [Read User Contacts](actions/read-user-contacts.md) | read | Retrieves a user's social contacts from OneAll. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discussion](actions/create-discussion.md) | create | Creates a LoudVoice discussion in OneAll. |
| [Delete Discussion](actions/delete-discussion.md) | delete | Deletes a LoudVoice discussion from OneAll. |
| [Get Discussion](actions/get-discussion.md) | read | Retrieves LoudVoice discussion details from OneAll. |
| [List Discussions](actions/list-discussions.md) | read | Retrieves all LoudVoice discussions from OneAll. |
| [Update Discussion](actions/update-discussion.md) | update | Updates a LoudVoice discussion in OneAll. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Publish User Content](actions/publish-user-content.md) | create | Publishes content to a user's social networks in OneAll. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Cast Vote](actions/cast-vote.md) | update | Casts a LoudVoice vote in OneAll. |
| [Delete Vote](actions/delete-vote.md) | delete | Deletes a LoudVoice vote from OneAll. |
| [Get Vote](actions/get-vote.md) | read | Retrieves a LoudVoice vote from OneAll. |
| [List Votes](actions/list-votes.md) | read | Retrieves all LoudVoice votes from OneAll. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Providers](actions/list-providers.md) | read | Retrieves all social providers from OneAll. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete SSO Session](actions/delete-sso-session.md) | delete | Deletes an SSO session from OneAll. |
| [Destroy Identity SSO Session](actions/destroy-identity-sso-session.md) | delete | Deletes an identity's SSO session from OneAll. |
| [Get Identity SSO Session](actions/get-identity-sso-session.md) | read | Retrieves an identity's SSO session from OneAll. |
| [Get SSO Session](actions/get-sso-session.md) | read | Retrieves SSO session details from OneAll. |
| [List SSO Sessions](actions/list-sso-sessions.md) | read | Retrieves all SSO sessions from OneAll. |
| [Start Identity SSO Session](actions/start-identity-sso-session.md) | update | Starts an SSO session for an identity in OneAll. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Identity](actions/delete-identity.md) | delete | Deletes a social identity from OneAll. |
| [Get Identity](actions/get-identity.md) | read | Retrieves social identity details from OneAll. |
| [List Identities](actions/list-identities.md) | read | Retrieves all social identities from OneAll. |
| [Relink Identity](actions/relink-identity.md) | update | Relinks a social identity to another user in OneAll. |
| [Synchronize Identity](actions/synchronize-identity.md) | update | Synchronizes a social identity with its network in OneAll. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Author](actions/create-author.md) | create | Creates a LoudVoice author in OneAll. |
| [Delete Author](actions/delete-author.md) | delete | Deletes a LoudVoice author from OneAll. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from OneAll. |
| [Get Author](actions/get-author.md) | read | Retrieves LoudVoice author details from OneAll. |
| [Get User](actions/get-user.md) | read | Retrieves a user's details from OneAll. |
| [List Authors](actions/list-authors.md) | read | Retrieves all LoudVoice authors from OneAll. |
| [List Users](actions/list-users.md) | read | Retrieves all site users from OneAll. |
| [Update Author](actions/update-author.md) | update | Updates a LoudVoice author in OneAll. |

