# Gender API Universal API Authentication

Every Gender API API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which Gender API connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your Gender API connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when Gender API has a default connection or only one valid connection.
