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


## Message Transformation

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |


## Message Endpoints

| Pattern       | Symbol        | Description and properties  |
| ------------- | ------------- | ------------ |