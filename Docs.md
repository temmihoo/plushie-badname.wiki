### Overview
The system is written in Javascript/NodeJS. It uses CoAP protocol to connect to devices. It uses the [CoAP-NPM](https://www.npmjs.com/package/coap) package. It starts with a module called 'Coap.js' which provides a wrapper over CoAP and exposes both CoAP server and client functionalities. 'CoapServer.js' and 'CoapClient.js' use 'Coap.js' to create separate server and client instances. 'Server.js' and 'Client.js' use 'CoapServer.js' and 'CoapClient.js' and pass required parameters to initiate server and client instances. They hide the CoAP specific functionalities.

A calendar module is introduced to use the CoAP functionalities. 'Event.js' generates random timed events that need to be triggered on time. 'Calendar.js' uses the 'Event.js' module, monitors the events and performs necessary actions by calling the CoAP functionalities.

The 'test' folder holds the unit-test scripts for each module.

### NPM packages used

[CoAP-NPM](https://www.npmjs.com/package/coap)

[periodic-task](https://www.npmjs.com/package/periodic-task)

[jshint](https://www.npmjs.com/package/jshint)

[gulp](https://www.npmjs.com/package/gulp)

[gulp-mocha](https://www.npmjs.com/package/gulp-mocha)

[gulp-jshint](https://www.npmjs.com/package/gulp-jshint)

[gulp-watch](https://www.npmjs.com/package/gulp-watch)