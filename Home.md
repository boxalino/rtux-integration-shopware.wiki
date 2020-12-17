Boxalino Narrative API is a REST API supporting a configurable JSON data structure as input and output.

The Boxalino Real Time User Experience (RTUX) Integration repository will consist of integration guidelines aiming to assist the integration teams assigned with the Boxalino project. It will provide code samples to the most commonly used default requests which covers the vast majority of cases for the typical Boxalino integration.

Before continuing, make sure that:
1. a narrative API endpoint has been provided for the Boxalino account 
2. the Boxalino account has an active data index (be it development or production)
3. the working setup is using the appropriate configurations (dev/test flags, API key, account name, etc)

Per request, the official **Narrative API Technical References** can be provided.

## Before you start
Before any API call can be done, the following dependencies have to be declared:

1. [Install the data exporter](https://github.com/boxalino/exporter-shopware6#setup), [configure](https://github.com/boxalino/exporter-shopware6/wiki) and do a full export
2. Enable the tracker (back-end configuration)
3. Declare the [Sorting model](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L23)
4. Get acquainted with the [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin) 

Optionally, you can use the [tag version 1.0.0](https://github.com/boxalino/rtux-integration-shopware/tree/1.0.0) as an idea on what is the base of the integration layer.

## Integration order
For an organic migration to the Boxalino eco-system, we recommend the integration order as described on [the Features Integration wiki](https://github.com/boxalino/rtux-integration-shopware/wiki/Features-Integration)

Before any API request can be done:
1. the [data index](https://github.com/boxalino/exporter-shopware6/wiki/SOLR-data-indexes) must exist 
2. the narratives must exist in [Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)

## Initial Setup
If you want to install the entire repository as available (for local/testing/demo environments), please check the [Initial Setup guidelines](https://github.com/boxalino/rtux-integration-shopware/wiki/Initial-Setup-(Boxalino-assisted))