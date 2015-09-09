This page presents supported patterns within EIP Designer and their typical usage intent. It also brings information of properties available on different elements.

## Channels

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |   
| [Channel](http://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageChannel.html)   |![Channel](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj16/Channel.gif)   | Generic tool for dealing with communication between a route's Endpoints. When linking Endpoint to another, channel is by default a [Point-to-Point Channel](http://www.enterpriseintegrationpatterns.com/patterns/messaging/PointToPointChannel.html). When linking a Endpoint to many others, implied channels become _de facto_ [Publish-Subscribe Channels](http://www.enterpriseintegrationpatterns.com/patterns/messaging/PublishSubscribeChannel.html). The `guaranteed` property also allows to design a [Gauranteed Delivery Channel](http://www.enterpriseintegrationpatterns.com/patterns/messaging/GuaranteedMessaging.html).
| Route Choice   |![Route Choice](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj16/ConditionalRoute.gif)   | Use a Route Choice when designing conditional routes on a Router. The `condition` property allows you to specify a boolean condition (using the expression language of your choice) to be evaluated for finding target path.

## Message Routing

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |
| [Content Based Router](http://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentBasedRouter.html)      |![Router](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Router.gif)   | Route message to different endpoints based on message content. `Type` property allows to specify if routing is based on `HEADER_VALUE`, `PAYLOAD_VALUE` or `PAYLOAD_TYPE`
| [Filter](http://www.enterpriseintegrationpatterns.com/patterns/messaging/Filter.html)   |![Filter](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Filter.gif)   | Filter uninteresting messages. The `Expression` property allows you to specify a boolean expression to evaluate against incoming messages (you may use arbitrary expression languages here).
| [Splitter](http://www.enterpriseintegrationpatterns.com/patterns/messaging/Sequencer.html)   |![Splitter](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Splitter.gif)   | Decompose a message into multiple elements, each of which may have to be processed in a different way.
| [Aggregator](http://www.enterpriseintegrationpatterns.com/patterns/messaging/Aggregator.html)   |![Aggregator](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Aggregator.gif)   | Combine multiples related messages as new one. The `Expression` property allows you to specify a boolean expression to evaluate against incoming messages to find those that should be aggregate (think of this as a correlation identifier research). It is usually associated with the `Part` property in order to specify the message part to apply expression on (`HEADER` or `PAYLOAD`). The `Strategy` property allows to refer a more global aggregation strategy existing in your system. Specification of this strategy is not in the scope of EIP.
| [Resequencer](http://www.enterpriseintegrationpatterns.com/patterns/messaging/Resequencer.html)   |![Resequencer](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Resequencer.gif)   | Process a stream of related but out-of-sequence messages back into the correct order. Inherits from Aggregator properties. The `StreamSequences` boolean property can be used to tell that messages should be released as soon as available (the contrary of a bulk/batch release strategy).
| [Composite Processor](http://www.enterpriseintegrationpatterns.com/patterns/messaging/DistributionAggregate.html)   |![Composite Processor](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/CompositeProcessor.gif)   | Maintain the overall message flow when processing a message consisting of multiple elements, each of which may require different processing.
| [Recipient List Router](http://www.enterpriseintegrationpatterns.com/patterns/messaging/RecipientList.html)   |![Recipient List Router](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/RecipientListRouter.gif)   | Route message to a list of recipients among many available endpoints. Determination of recipients is done dynamically. Share the same properties as Router.

## Message Transformation

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |
| [Translator / Transformer](http://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageTranslator.html)   |![Transformer](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Transformer.gif)   | Generic transformation of message data format into another.
| [Content Enricher](http://www.enterpriseintegrationpatterns.com/patterns/messaging/DataEnricher.html)   |![Content Enricher](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Enricher.gif)   | Enrich incoming message with data later required with message recipient. The property `Part` can be used to tell which part of message should be enriched (`HEADER` or `PAYLOAD`). Enricher may also refer to a `Service Reference` through an invocation in order to specify that enrichment is done with externally retrieved data.
| [Content Filter](http://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentFilter.html)   |![Content Filter](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/ContentFilter.gif)   | Remove unimportant data items from a message leaving only important items. 

## Message Endpoints

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |
| [Messaging Gateway](http://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingGateway.html)   |![Gateway](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Gateway.gif)   | Encapsulate access to the messaging system from the rest of the application. Gateway may be used as starting Endpoint when defining route or as target Endpoint when passing message to other system.
| [Service Activator](http://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingAdapter.html)   |![Service Activator](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/ServiceActivator.gif)   | Reference activation/invocation of an external service (via various messaging technologies and via non-messaging techniques). Use this Endpoint to design a Request-reply interaction with out-of-system service.

## Other concepts

Beyond the set of base EI Patterns, we found interesting to introduced other concepts in order to bring continuity with other software enterprise design activities. This concepts are for now grouped into the `References` tool section that is only visible and available when activating the `References` layer onto the route design diagram.

| Concept       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |
| Service Reference   |![Service Reference](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj16/ServiceReference.gif)   | Reference  of an external service that may be used as an external message recipient or as a data provider for enrichment.
| Service Invocation   |![Service Invocation](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj16/ServiceInvocation.gif)   | Specify the usage of a Service Reference from a route Endpoint. Properties such as `Context` or `OperationName` allows you to specify the nature of service invocation.


