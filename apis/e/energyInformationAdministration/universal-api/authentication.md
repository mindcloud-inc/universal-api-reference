# Energy Information Administration Universal API Authentication

Every Energy Information Administration API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which Energy Information Administration connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your Energy Information Administration connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [Energy Information Administration action](README.md#actions-53) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when Energy Information Administration has a default connection or only one valid connection.
