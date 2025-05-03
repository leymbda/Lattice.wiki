# Shard Resource

Shards are how the Discord gateway API handle connections, where larger bots spread their load across multiple shards. Lattice works by connecting a pool of host machines to each handle multiple gateway shards. This abstracts away sharding complexity to provide a simple restful API for gateway operations.

A shard represents a gateway shard which can be moved across hosts. A shard instance is the individual connection for that shard. When transferring, a shard may have multiple instances, however only one will be actively sending events at a time.

Shards are orchestrated through the app and follow recommended sharding from the Discord API, so there are only read operations available for this resource.

## Structures

### Shard Structure

| Field  | Type        | Description                        |
| ------ | ----------- | ---------------------------------- |
| id     | string      | The ID of the shard                |
| appId  | string      | The ID of the app the shard is for |
| status | ShardStatus | The current status of the shard    |

<br />

### Shard Status Enum

| Name         | Value | Description                                                                         |
| ------------ | ----- | ----------------------------------------------------------------------------------- |
| NotStarted   | 0     | The shard has not been added to the host pool yet                                   |
| Starting     | 1     | The shard has been assigned to a host but not yet active                            |
| Active       | 2     | The shard is currently connected to the Discord API                                 |
| Transferring | 3     | The shard is active, but will be transferring to a new host soon (with no downtime) |
| ShuttingDown | 4     | The shard has been requested to shut down but has not completed yet                 |
| Shutdown     | 5     | The shard is no longer running                                                      |

<br />

### Shard Instance Structure

| Field  | Type                | Description                                     |
| ------ | ------------------- | ----------------------------------------------- |
| id     | string              | The ID of the shard the instance is for         |
| appId  | string              | The ID of the app the shard instance is for     |
| nodeId | guid                | The ID of the host machine running the instance |
| status | ShardInstanceStatus | The current status of the shard                 |

<br />

### Shard Instance Status Enum

| Name         | Value | Description                                                                  |
| ------------ | ----- | ---------------------------------------------------------------------------- |
| NotStarted   | 0     | The shard instance has not been assigned to a host yet                       |
| Starting     | 1     | The shard instance has been assigned to a host but not yet active            |
| Active       | 2     | The shard instance is currently connected to the Discord API                 |
| ShuttingDown | 4     | The shard instance has been requested to shut down but has not completed yet |
| Shutdown     | 5     | The shard instance is no longer running                                      |

<br />

## List Shards - `GET /apps/{app.id}/shards`

Get a list of all shards associated with the app. Only returns shards with an orchestrator active. Returns an array of shards.

<br />

## List Shard Instances - `GET /apps/{app.id}/shard-instances`

Get a list of all shard instances associated with the app. Only returns shard instances with an orchestrator active. Returns an array of shard instances.