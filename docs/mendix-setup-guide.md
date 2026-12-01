# Mendix setup guide

This guide is for both DC and CT teams. Use [REST](integration-contract.md) when one app needs an immediate response. Use [RabbitMQ](rabbitmq-setup.md) for updates the other app can read later.

## 1. Connect the apps with REST

The CT calls `POST /orders` with the order details and `order_price`, before it knows the truck, ETA, or winning bid. The DC plans staging and reserves a dock, then returns the pickup appointment (`start_loading_time`), at least 24 hours after accepting the order. The CT tenders against that appointment and then calls `POST /orders/{order_id}/truck-assignment` with `truck_id` and the winning bid as `transport_cost`. Both price fields use non-negative integer CU.

For both REST and RabbitMQ, map event times to Mendix `Date and time` values internally. Check that the wire format is a UTC string with whole seconds and a trailing `Z` (for example, `2026-11-28T10:02:00Z`), not a local date/time or a number. Use synchronized system clocks.

1. Create an `Integration` module in Mendix. For each JSON request or response your app uses, create a **JSON Structure** and the import or export mapping you need. Prefer non-persistent entities for these temporary messages.
2. Add a **Published REST Service** at `rest/integration/v1`. Add both POST operations in the DC app. Create import mappings for both requests and an export mapping for the order response. Truck assignment returns HTTP 204 with no body.
3. In a microflow, validate the imported fields before saving anything to your app's domain model. Return the agreed HTTP status and error body when a request fails.
4. In the CT app, use **Call REST Service** in a microflow. Store the DC app's base URL in an environment-specific constant. The URL must be reachable from the CT runtime; `localhost` only works if both apps run on the same machine.
5. Test both REST operations in Postman before connecting the apps. Check that the order can be created without an assignment, that the shared 24-hour minimum is met, and that assigning a truck leaves the appointment unchanged. Use a shorter lead time only for isolated internal testing. The API specification tells you what to build, but it does not implement the service for you.

Mendix docs: [Publish REST](https://docs.mendix.com/refguide/publish-a-rest-service/) · [Consume REST](https://docs.mendix.com/howto/integration/consume-a-rest-service/)

## 2. Set up RabbitMQ in Mendix

1. Email [Wouter Deen (group 7)](mailto:s.w.deen@student.utwente.nl) to request your team's RabbitMQ username and password. Include your Canvas group number and role. You do not need to request a queue or bindings separately. Allow one to two weekdays for a response; you can install the connector while you wait.
2. Open your app in **Mendix Studio Pro**. Open the **Marketplace** from Studio Pro, search for [RabbitMQ by RapidData Technologies](https://marketplace.mendix.com/link/component/305907/RapidData-Technologies/RabbitMQ), and click **Download** to import it into your open app. Confirm that the `RabbitMQ` module appears in **App Explorer**. This guide uses module version `1.0.0` (listed minimum Mendix `11.6`, built with `11.12.2`). Check compatibility before importing. If you use a different connector, follow its own action names and instructions.
3. Add the connector's Java libraries. A JAR is a Java library file; copy it into the app folder on disk, not into **App Explorer**.
    1. In Studio Pro's top menu, select **App > Show App Directory in Explorer**. In the folder that opens, find the `.mpr` app file and open the `userlib` folder next to it. If `userlib` is missing, choose **App > Synchronize App Directory** in Studio Pro and check again. If it is still missing, create a folder named `userlib` next to the `.mpr` file.
    2. In `userlib`, look for files beginning with `amqp-client-` and `slf4j-api-`. If you already have a compatible version of a library, keep it and skip that download. If you have an older version or see multiple versions, check with your team before replacing or removing files; another module may use them. Do not add a second version alongside an existing one.
    3. For each missing library, open its Maven Central page and download the plain binary JAR: [`amqp-client` 5.21.0](https://central.sonatype.com/artifact/com.rabbitmq/amqp-client/5.21.0) (`amqp-client-5.21.0.jar`) and [`slf4j-api` 2.0.13](https://central.sonatype.com/artifact/org.slf4j/slf4j-api/2.0.13) (`slf4j-api-2.0.13.jar`). These are the minimum versions. Do not download the `-sources.jar`, `-javadoc.jar`, or `.pom` file. Copy the downloaded `.jar` files from **Downloads** into `userlib`. Do not unzip them.
    4. Return to Studio Pro and select **App > Synchronize App Directory** (or press **F4**). If the app is running locally, stop it. Click **Run Locally** to rebuild the app and check the **Console** for Java compilation errors. A successful build does not verify the broker connection.
4. Configure the connector for the shared broker. For local testing, open **App Explorer > App > Settings**, select **Configurations**, edit the local configuration, and open its **Constants** tab. Add overrides for the constants below. For a deployed app, set the same overrides in that environment's configuration rather than editing the module defaults.

    | Constant                    | Value                         |
    | --------------------------- | ----------------------------- |
    | `RabbitMQ.Host`             | `rabbitmq.unsea.nl`           |
    | `RabbitMQ.PortNumber`       | `5672`                        |
    | `RabbitMQ.UserNameRabbitMQ` | Your team's RabbitMQ username |
    | `RabbitMQ.PasswordRabbitMQ` | Your team's RabbitMQ password |

    Do not commit passwords. AMQP TLS is not configured, so do not send sensitive data over this connection.

5. Look up your inbound queue in the [actor registry](actor-registry.md). See the RabbitMQ topology guide for the [vhost and exchange](rabbitmq-setup.md#1-set-up-the-exchange-and-queues) and the [routing keys](rabbitmq-setup.md#2-route-messages-to-the-right-queue).

## 3. Send and receive messages

**Send a message**

1. Save the business change and keep a persistent copy of the outgoing message so you can retry it.
2. Export the message to a JSON string and call `PublishToRabbitMQ` with the exchange, routing key, and body. Use the parameter names shown in your installed action.
3. Mark the record as sent only if the action returns successfully. A successful return does not necessarily prove RabbitMQ received the message or the other app processed it.

**Receive a message**

1. In a microflow, call `ConsumeFromRabbitMQ` to read one message from your team's queue. Stop if there is no message. Check how the installed action reports empty results and errors.
2. Save the raw JSON, identify the message type, and import it with the matching mapping. Validate it before applying the update.
3. Run the microflow from a scheduled event or a bounded polling loop. Avoid overlapping runs. Choose a frequency that keeps updates responsive, and use the event timestamp in the payload when present rather than the time the message was polled.

## 4. Test before connecting the teams

- Send one message and check that it reaches the right queue and updates the receiving app.
- Try an empty queue, invalid JSON, a duplicate message, and messages arriving out of order.
- Check when your connector acknowledges received messages and how it handles failures. A broker acknowledgement does not confirm that the other app saved the update.

The connector instructions were checked against the module documentation on 25 November 2026. Installation and runtime behaviour were not tested in Mendix here, so run these checks before relying on the connector.

Optional reading: [Installing Marketplace content](https://docs.mendix.com/appstore/use-content/) · [RabbitMQ tutorials](https://www.rabbitmq.com/tutorials) · [AsyncAPI document structure](https://www.asyncapi.com/docs/concepts/asyncapi-document/structure) · [AsyncAPI AMQP bindings](https://www.asyncapi.com/docs/reference/bindings/amqp)

> AI Disclaimer: this guide was partially generated using GPT-6.2-Sol. The instructions here might contain errors, for which the authors take no responsibility.
