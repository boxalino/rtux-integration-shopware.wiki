Boxalino Winning Interactions platform is provided through Boxalino Narrative API: a REST API supporting a configurable JSON data structure as input and output.

This repository provides you samples of how to access to this API through the [framework layer](https://github.com/boxalino/rtux-shopware). You will therefore not need to access the API directly.

The Boxalino Real Time User Experience (RTUX) Integration repository consists of integration guidelines aiming to assist the integration teams assigned with the Boxalino project. It will provide code samples to the most commonly used default requests which covers the vast majority of cases for the typical Boxalino integration.

For your information, here is the official [Narrative API Technical References](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference).

**If you are new to using Boxalino in a Shopware environment, please have first a look at our introduction documentation [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware6)

## Before you start
Before trying to make any API call, make sure you have followed these steps:

1. Make sure you have received your access credentials (Account, API key (dev/prod), API secret (dev/prod), JS API Server Key, REST API Url, Password (exporter/admin))
2. [Install the data integration repository](https://github.com/boxalino/data-integration-shopware6#Setup)
3. Execute a full product data export successfully (either in the development or the production data index) as explained here: [Configure the data exporter](https://github.com/boxalino/data-integration-shopware6/wiki) 
4. Complete the general configurations of the [framework layer](https://github.com/boxalino/rtux-shopware): [Configurations](https://github.com/boxalino/rtux-shopware/wiki/Configurations) 
4. Enable the JavaScript tracker in the [framework layer](https://github.com/boxalino/rtux-shopware): [Tracker](https://github.com/boxalino/rtux-shopware/wiki/Tracker)
5. Declare the [Sorting model](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L23)
6. Get acquainted with our back-end: [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin) 

**We recommend that you do a go-live already when you have completed these 6 points without any API calls integrated, so that Boxalino can prepare your Data Science Ecosystem environment and start to collect statistics (particularly important if your first project includes search).

Optionally, you can use the [tag version 1.0.0](https://github.com/boxalino/rtux-integration-shopware/tree/1.0.0) as an idea on what is the base of the integration layer.

## Integration order
For an organic migration to the Boxalino eco-system, we recommend the integration order as described on [the Features Integration wiki](https://github.com/boxalino/rtux-integration-shopware/wiki/Features-Integration)

Keep in mind that before any API request can be done:
1. the [data index](https://github.com/boxalino/exporter-shopware6/wiki/SOLR-data-indexes) must exist
2. if you exported data in dev, you must set the request parameter dev = true, if you have exported the data in prod, you must set it to false
3. the narratives must exist in [Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)
4. if you have published your narratives in the admin, you can set the request parameter test = false, but if you only click on test, you must set it to true (5 minutes cache apply). 

## Initial Setup
If you want to install the entire repository as available (for local/testing/demo environments), please check the [Initial Setup guidelines](https://github.com/boxalino/rtux-integration-shopware/wiki/Initial-Setup-(All-At-Once))