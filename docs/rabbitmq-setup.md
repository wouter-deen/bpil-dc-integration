# RabbitMQ topology

This page defines the exchange, queues, and routing keys used by CT, DC, and TC. For application configuration, see the [Mendix setup guide](mendix-setup-guide.md).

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

The Canvas group number is the actor's instance ID. Look up your inbound queue in the [actor registry](actor-registry.md). When publishing, use the **receiving team's** group number in the routing key. In this table, \(x\), \(y\), and \(z\) stand for the group numbers of the receiving DC, CT, and TC, respectively. Substitute the actual group number; a wrong number can route the message to another team or leave it unrouted.

| Routing key                       | Destination queue    | Sent by | Message type                    |
| --------------------------------- | -------------------- | ------- | ------------------------------- |
| `dc.`\(x\)`.arrival.update`       | `bpil.dc.`\(x\)`.in` | CT      | `incoming_order_update`         |
| `dc.`\(x\)`.arrival.actual`       | `bpil.dc.`\(x\)`.in` | CT      | `actual_arrival`                |
| `ct.`\(y\)`.schedule.update`      | `bpil.ct.`\(y\)`.in` | DC      | `outgoing_order_update`         |
| `ct.`\(y\)`.loading.confirmation` | `bpil.ct.`\(y\)`.in` | DC      | `outgoing_loading_confirmation` |
| `ct.`\(y\)`.tc.price_offer`       | `bpil.ct.`\(y\)`.in` | TC      | `price_offer`                   |
| `ct.`\(y\)`.tc.truck_move`        | `bpil.ct.`\(y\)`.in` | TC      | `truck_move`                    |
| `ct.`\(y\)`.tc.handover_notice`   | `bpil.ct.`\(y\)`.in` | TC      | `handover_notice`               |
| `tc.`\(z\)`.ct.request`           | `bpil.tc.`\(z\)`.in` | CT      | `transport_request`             |
| `tc.`\(z\)`.ct.confirmation`      | `bpil.tc.`\(z\)`.in` | CT      | `confirmation`                  |
| `tc.`\(z\)`.offer.new`            | `bpil.tc.`\(z\)`.in` | TC      | `transport_offer`               |
| `tc.`\(z\)`.offer.response`       | `bpil.tc.`\(z\)`.in` | TC      | `offer_response`                |
| `tc.`\(z\)`.offer.closed`         | `bpil.tc.`\(z\)`.in` | TC      | `offer_closed`                  |

The current CT groups are \(y \in \{1, 2\}\) and TC groups are \(z \in \{9, 10, 11, 12, 17\}\), as listed in the [actor registry](actor-registry.md). Bind each listed key individually because `bpil.v1` is a direct exchange. The `message_type` in the JSON body remains the source of truth; routing keys are used for routing only. CT–TC payload schemas remain outside the scope of this DC–CT contract.

The [integration contract](integration-contract.md) also lists `TruckLoaded` (DC → CT) for when the truck has finished loading **and departed**. It is separate from `outgoing_loading_confirmation`, which is sent when loading finishes. The routing key and payload for `TruckLoaded` still need to be agreed.

## 3. Message format

Send messages as **UTF-8 JSON** so set the content type to `application/json`. Send the payload directly, without an extra wrapper object. See the examples.

## Further reading

- [RabbitMQ exchanges](https://www.rabbitmq.com/docs/exchanges)
- [RabbitMQ tutorial: acknowledgements and message durability](https://www.rabbitmq.com/tutorials/tutorial-two-java)
