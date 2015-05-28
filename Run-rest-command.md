Use [HMC](http://localhost:9001/hmc/hybris)

1. Add `webservicegroup`.

1. Add `users/usergroup` to `webservicegroup`.

1. Use [http://localhost:9001/ws410/](http://localhost:9001/ws410/) manual run web service (for example run [http://localhost:9001/ws410/rest/countries](http://localhost:9001/ws410/rest/countries) query. Use basic authorization with user from step `2`.

You can use or [RestClient](http://code.fosshub.com/WizToolsorg-RESTClient/downloads) as describe on manual or [postman](https://chrome.google.com/webstore/detail/postman-rest-client-packa/fhbjgbiflinjbdggehcddcbncdddomop) or any other REST tool.

You can use the following scripts:
*  [`jMeterTestSuite-Hybris-Order-Placement.jmx`](https://github.com/sanabramov/prototype/blob/master/utils/jmeter/jMeterTestSuite-Hybris-Order-Placement.jmx)
* [`test-country-list-json.postman_collection`](https://github.com/sanabramov/prototype/blob/master/utils/jmeter/test-country-list-json.postman_collection)

List web services describe [here](https://wiki.hybris.com/display/release5/API+Usage+Examples).