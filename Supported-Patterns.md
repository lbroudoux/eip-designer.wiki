## Channels

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |   


## Message Routing

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |
| [Content Based Router](http://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentBasedRouter.html)      |![Router](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Router.gif)   | Route message to different endpoints based on message content. `Type` property allows to specify if routing is based on `HEADER_VALUE`, `PAYLOAD_VALUE` or `PAYLOAD_TYPE`|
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
| [Content Enricher](http://www.enterpriseintegrationpatterns.com/patterns/messaging/DataEnricher.html)   |![Content Enricher](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/Enricher.gif)   | Enrich incoming message with data later required with message recipient. The property `Part` can be used to tell which part of message should be enriched (`HEADER` or `PAYLOAD`).
| [Content Filter](http://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentFilter.html)   |![Content Filter](https://raw.githubusercontent.com/lbroudoux/eip-designer/master/plugins/com.github.lbroudoux.dsl.eip.edit/icons/full/obj64/ContentFilter.gif)   | Remove unimportant data items from a message leaving only important items. 

## Message Endpoints

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |