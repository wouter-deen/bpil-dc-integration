# RabbitMQ topology

This page defines the exchange, queues, and routing keys used by CT and DC. For application configuration, see the [Mendix setup guide](mendix-setup-guide.md).

## 1. Set up the exchange and queues

A publisher sends a message to an **exchange**. The exchange uses the message's **routing key** to choose a **queue**, where the message waits for a consumer to read it. Teams have inbound queues only; they publish directly to the exchange and do not need outbound queues.

Use these settings:

| Setting              | Value                                      |
| -------------------- | ------------------------------------------ |
| Virtual host (vhost) | `/`                                        |
| Exchange name        | `bpil.v1`                                  |
| Exchange type        | Direct: the routing key must match exactly |
| Exchange options     | Durable, auto-delete off                   |
| Queue type           | Classic                                    |
| Queue options        | Durable, exclusive off, auto-delete off    |

**Durable** means the exchange or queue survives a RabbitMQ restart. It does not, by itself, mean the messages survive. Turning off **auto-delete** prevents automatic removal when consumers or bindings disappear. Turning off **exclusive** means a queue is not tied to a single connection.

Create the queues and their **bindings** (the routing rules below) before sending messages. Use one logical consumer per queue. Different actor instances must not share a queue.

## 2. Route messages to the right queue

The Canvas group number is the actor's instance ID. Look up your inbound queue in the [actor registry](actor-registry.md). When publishing, use the **receiving team's** group number in the routing key. The table and AsyncAPI specs use group `1` as an example. A wrong number can route the message to another team or leave it unrouted.

| Routing key                 | Destination queue | Sent by | Message type             |
| --------------------------- | ----------------- | ------- | ------------------------ |
| `dc.1.arrival.update`       | `bpil.dc.1.in`    | CT      | `LoadingScheduleUpdated` |
| `dc.1.arrival.actual`       | `bpil.dc.1.in`    | CT      | `TruckArrived`           |
| `ct.1.schedule.update`      | `bpil.ct.1.in`    | DC      | `TruckETAUpdated`        |
| `ct.1.loading.confirmation` | `bpil.ct.1.in`    | DC      | `LoadingCompleted`       |

For example, CT sends a `LoadingScheduleUpdated` message to exchange `bpil.v1` with routing key `dc.1.arrival.update`. RabbitMQ places it in queue `bpil.dc.1.in`, which DC reads.

The [integration contract](integration-contract.md) also lists `TruckLoaded` (DC → CT) for when the truck has finished loading **and departed**. It is separate from `LoadingCompleted`, which is sent when loading finishes. The routing key and payload for `TruckLoaded` still need to be agreed.

## 3. Message format

Send messages as **UTF-8 JSON** so set the content type to `application/json`. Send the payload directly, without an extra wrapper object. See the examples.

## Further reading

- [RabbitMQ exchanges](https://www.rabbitmq.com/docs/exchanges)
- [RabbitMQ tutorial: acknowledgements and message durability](https://www.rabbitmq.com/tutorials/tutorial-two-java)
