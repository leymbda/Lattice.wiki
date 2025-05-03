# App Resource

An app is a representation of a Discord app in Lattice. Once configured, an app is what determines how the gateway is connected to, and where the gateway events can be sent.

## Structures

### App Structure

| Field             | Type                      | Description                                                                      |
| ----------------- | ------------------------- | -------------------------------------------------------------------------------- |
| id                | string                    | The app's ID (same as the Discord app's ID)                                      |
| privilegedIntents | Privileged Intents object | The app's privileged intents, as of last sync with the Discord API               |
| disabledReasons   | int                       | Bitfield of disabled app reasons                                                 |
| intents           | int                       | Bitfield of intents to connect to the Discord gateway with                       |
| shardCount        | int                       | The maximum number of shards the app is configured to be allowed to connect with |
| handler           | Handler object?           | The handler configured to use when gateway events are received                   |

<br />

### Privileged Intents Structure

| Field                 | Type | Description                                                                              |
| --------------------- | ---- | ---------------------------------------------------------------------------------------- |
| messageContent        | bool | Whether the app has the message content intent approved                                  |
| messageContentLimited | bool | If the message content intent is enabled but not approved for a non-verified Discord app |
| guildMembers          | bool | Whether the app has the guild members intent approved                                    |
| guildMembersLimited   | bool | If the guild members intent is enabled but not approved for a non-verified Discord app   |
| presence              | bool | Whether the app has the presence intent approved                                         |
| presenceLimited       | bool | If the presence intent is enabled but not approved for a non-verified Discord app        |

<br />

### Handler Structure

The handler structure is polymorphic to represent multiple potential handler types. These types are as listed below.

#### Webhook Handler Structure

| Field            | Type   | Description                                    |
| ---------------- | ------ | ---------------------------------------------- |
| endpoint         | string | The webhook endpoint to send events to         |
| ed25519PublicKey | string | The Ed25519 public key to validate events with |

#### Service Bus Handler Structure

| Field     | Type   | Description                                         |
| --------- | ------ | --------------------------------------------------- |
| queueName | string | The name of the service bus queue to send events to |

<br />

### Disabled Reasons Structure

| Field           | Type | Description                      |
| --------------- | ---- | -------------------------------- |
| disabledReasons | int  | Bitfield of disabled app reasons |

<br />

## Register App - `POST /apps`

Registers an application for use with Lattice. Returns the app that was created on success.

### JSON Params

| Parameter       | Type   | Description                         |
| --------------- | ------ | ----------------------------------- |
| discordBotToken | string | The Discord application's bot token |

<br />

## Get App - `GET /apps/{app.id}`

Fetch the given application. Returns the app on success.

<br />

## Update App - `PATCH /apps/{app.id}`

Update properties for an app. Disabled reasons can be changed independently through add/remove disabled app reason endpoints. Returns the updated app on success.

### JSON Params

| Parameter        | Type                 | Description                                                         |
| ---------------- | -------------------- | ------------------------------------------------------------------- |
| discordBotToken? | string               | The app's regenerated Discord token                                 |
| intents?         | int                  | The intents to use when connecting to the Discord gateway           |
| shardCount?      | int                  | The maximum number of shards to connect to the Discord gateway with |
| handler?         | Handler JSON params? | The new handler to use, where `null` removes the handler            |

#### Handler JSON Params

The handler is polymorphic to determine the type of handler to create. The valid types are below.

##### Webhook Handler JSON Params

| Parameter | Type   | Description                                |
| --------- | ------ | ------------------------------------------ |
| endpoint  | string | The endpoint Lattice should send events to |

##### Service Bus Handler JSON Params

| Parameter        | Type   | Description                               |
| ---------------- | ------ | ----------------------------------------- |
| connectionString | string | The connection string for the service bus |
| queueName        | string | The name of the queue to send events to   |

<br />

## Delete App - `DELETE /apps/{app.id}`

Removes the app from Lattice. Returns no content on success.

<br />

## Sync App Privileged Intents - `POST /apps/{app.id}/sync-privileged-intents`

Triggers a privileged intents sync with the Discord API. This updates the `privilegedIntents` for the app to reflect approvals on Discord. Returns the privileged intents on success.

<br />

## Add Disabled App Reason - `PUT /apps/{app.id}/disabled-reasons/{disabledAppReason}`

Adds a disabled reason to the app. Uses the integer representation of the reason in the payload and adds idempotently. Returns the app's updated disabled reasons on success.

<br />

## Remove Disabled App Reason - `DELETE /apps/{app.id}/disabled-reasons/{disabledAppReason}`

Removes a disabled reason from the app. Uses the integer representation of the reason in the payload and adds idempotently. Returns the app's updated disabled reasons on success.