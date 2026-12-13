# DC–CT integration contract

Version 0.2.0 | Proposed for agreement

This contract follows the concepts and relationships defined in the [BPIL integration ontology](ontology.md).

## Scope and responsibilities

DCs determine staging and loading durations and carry out both tasks. CTs track truck locations. All DC communication is with CTs. CTs relay relevant information to the executing TC, so DC never calls a TC. Tendering and consolidation (i.e., selecting the cheapest transport company for a given order) is managed by the CTs.

## Service catalogue

The service catalogue describes all the messages we have. Use the schema or message name when looking up message payloads in [OpenAPI](../contracts/REST%20API/dc-api.yaml) or AsyncAPI ([DC](../contracts/RabbitMQ/dc-asyncapi.yaml), [CT](../contracts/RabbitMQ/ct-asyncapi.yaml)). Use the receiving group's number on Canvas as the numeric segment of each RabbitMQ routing key. The examples below use group `1`. See the [RabbitMQ topology](rabbitmq-setup.md) for queue bindings.

| Catalogue name           | Sender → receiver | Schema or message name          | Endpoint or routing key              | Trigger                                                     |
| ------------------------ | ----------------- | ------------------------------- | ------------------------------------ | ----------------------------------------------------------- |
| `OrderCreated`           | CT → DC           | `new_order`                     | REST `POST /orders`                  | CT receives a new order                            |
| `LoadingScheduleCreated` | DC → CT           | `new_order_response`            | REST HTTP `200`                      | DC reserves the pickup appointment                          |
| `TruckAssigned`          | CT → DC           | `truck_assignment`              | REST `POST /orders/{order_id}/truck-assignment` | CT selects a TC and truck after tendering |
| `LoadingScheduleUpdated` | CT → DC           | `incoming_order_update`         | RabbitMQ `dc.1.arrival.update`       | Expected arrival changes                                    |
| `TruckETAUpdated`        | DC → CT           | `outgoing_order_update`         | RabbitMQ `ct.1.schedule.update`      | Planned dock, loading start, or estimated departure changes |
| `TruckArrived`           | CT → DC           | `actual_arrival`                | RabbitMQ `dc.1.arrival.actual`       | Truck physically reaches the DC                             |
| `LoadingCompleted`       | DC → CT           | `outgoing_loading_confirmation` | RabbitMQ `ct.1.loading.confirmation` | Loading finishes for one order                              |

## Lifecycle from DC perspective

1. When the CT receives an order, it submits it via `POST /orders` without a truck ID, arrival ETA, or winning bid. The DC plans staging so the goods can be ready on time, reserves a dock for loading, and returns HTTP 200 with the booked schedule. The appointment (`start_loading_time`) must be at least 24 hours after the DC accepts the order.
2. The CT uses the booked appointment in its existing bidding flow. Once a TC and truck are selected, the CT sends `truck_id` and `transport_cost` via `POST /orders/{order_id}/truck-assignment`. The DC returns HTTP 204 without changing the appointment. The CT communicates the booked schedule to the selected TC, whose truck is expected at the DC by the appointment time.
3. After assignment is recorded, the CT publishes ETA revisions. An ETA is a prediction, not a change to the appointment. If the DC revises a dock or time, it publishes the changed schedule and the CT relays it to the TC.
4. CT publishes actual arrival. DC loads only when truck is present, staging complete, and a dock is available. If actual arrival changes dock availability or loading plans, DC may reschedule the arriving order and other affected orders. DC publishes one schedule update per changed order, using that order’s `order_id`.
5. DC publishes confirmation after loading completes. The CT may then authorize onward movement, but CT must wait for all orders assigned to a truck at this DC before departure in case of consolidated orders (multiple orders in one truck).

> [!NOTE]
> Note that loading may only begin once the truck's actual arrival has been confirmed, regardless of its estimated arrival time (ETA). In our simulation, we only care about the 'happy' flow, and not the 'sad' flow, meaning we expect every operation to succeed. This keeps us focused on the main task: showcasing business process integration, not full realism.

## General rules & using standard units

Use of standard units:

- Event times in REST and RabbitMQ use ISO 8601 UTC strings at whole-second precision (`YYYY-MM-DDTHH:mm:ssZ`, e.g., `2026-11-28T10:02:00Z`).
- Durations use integer seconds, not timestamp strings.
- Quantity fields use shared standard quantity units (QU).
- Price and cost fields use shared standard cost units (CU).
- Distance fields use shared standard distance units (DU).
- Duration, quantity, distance, price and cost amounts are non-negative integers. Per-unit operating rates may be fractional.
- Round calculated durations up to the nearest whole second.

**Simulation timing.** The 24-hour minimum applies to shared CT–DC integrations, including joint demos. Isolated internal tests (for example, a DC testing its own app) may use a shorter lead time to exercise the flow in seconds or minutes. Use ordinary UTC timestamps and synchronized system clocks, not a separate simulation clock.

### Rules for standard units

#### Staging and loading

1. Staging may begin before a truck arrives at the DC. Loading may only begin once the goods have been staged, the truck has arrived, and a loading dock is available.
2. Each loading dock accommodates a maximum of one truck at a time. Each DC has 3 loading docks.

#### Trucks and transportation

3. A truck can carry a maximum of 100 QU.
4. A truck carrying exactly 100 QU is considered a full truckload (FTL). A truck carrying less than 100 QU of cargo is considered a less-than-truckload (LTL).
5. Multiple orders may be transported by the same truck, provided their combined quantity does not exceed the truck's capacity. Individual orders may not be split across trucks.
6. Each TC initially operates 5 trucks.
7. Trucks travel at a constant speed of 5 DU per second, regardless of their load.
8. Unloading a quantity $q$ of goods at the customer takes $t_u = \lceil q / 5 \rceil$ seconds.
9. Trucks cannot travel while being loaded or unloaded and cannot execute multiple journeys simultaneously. The CT is responsible for tracking their locations and movements.

#### Costs and revenue

> [!WARNING]
> The rules below are applicable to TCs and CTs, not DCs. Since this integration contract is written from the DC perspective, CTs and TCs are expected to discuss and finalize these rules among themselves. Note that CTs and DCs do NOT have money, nor do they earn it. Prices and costs are simulation values, not billing or payments by the CT or DC. This is an abstraction, we do not aim to mimic the real world.

10. Operating a truck costs 1 CU per DU travelled, regardless of its load. Both loaded and empty journeys incur this cost.
11. A truck incurs a cost of 0.5 CU per second while waiting, loading or unloading.
12. TCs deterministically calculate their own bids based on expected costs and round the final total up to the nearest whole CU before submitting it. They do not deviate from these rules to gain an unfair advantage over other TCs.
13. The CT supplies `order_price` at order submission. After the DC books the pickup slot, the CT selects the TC with the lowest eligible bid and supplies that bid amount as `transport_cost` in the truck assignment. The DC does not calculate either value.

## Communication rules

### REST

Use HTTP 400 for invalid requests, 409 for conflicts and 503 for temporary unavailability. E.g., repeated new order requests with the same order ID return HTTP 409. For truck assignment, return 404 if the order does not exist. Repeating the same truck ID and transport cost returns 204; attempting to record a different assignment returns 409. The REST `Error` schema contains `code` and `message`.

## RabbitMQ

We use RabbitMQ for asynchronous updates between Control Towers and Distribution Centers, plus offer lifecycle notifications to Transport Companies, following the [publish–subscribe (pub/sub) pattern](https://www.geeksforgeeks.org/system-design/what-is-pub-sub/). Senders publish events to the `bpil.v1` direct exchange. RabbitMQ routes each event to queues whose bindings exactly match its routing key, and receiving teams consume events from their inbound queues. TC offer and CT–TC routing keys are listed in the [RabbitMQ topology guide](rabbitmq-setup.md); their payload schemas remain outside this DC–CT contract.

See the [RabbitMQ topology guide](rabbitmq-setup.md) for exchange settings, routing keys, and queue bindings, and the [Mendix setup guide](mendix-setup-guide.md#2-set-up-rabbitmq-in-mendix) for how to connect to the broker and send and receive messages.
