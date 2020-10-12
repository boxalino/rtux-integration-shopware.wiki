**The Shopware6 exporter is available as a stand-alone repository & plugin https://github.com/boxalino/exporter-shopware6**
**The complete documentation is available on the [exporter-shopware6 wiki page](https://github.com/boxalino/exporter-shopware6/wiki)**

A command line request is also available:
https://github.com/boxalino/exporter-shopware6/blob/master/src/Service/ExporterCommand.php

The exporter creates CSV for every Shopware _component_ as configured in your plugin administration view:
1. products : with adjacent items (categories, description, price, visibility, properties, etc)
2. customers
3. transactions

### INTEGRATION
Due to the custom nature of the exporter, the used interfaces are to be defined in the ** Boxalino integration layer** plugin.
For a generic out-of-the-box integration, the following aspects are to be configured:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml

##### Updating exporter segments
ANY OF THE EXPORTER ITEMS CAN BE UPDATED IN THE INTEGRATION PLUGIN BY FOLLOWING [THE SYMFONY DOCUMENTATION on how to decorate services](https://symfony.com/doc/current/service_container/service_decoration.html)

### Setting up scheduled tasks (cron jobs) for the export
There are 2 ways to do so:
1. By following the Shopware way:
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L30
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L35
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask
2. Via command line (which can be added to your server jobs)
`` php bin/console boxalino-exporter:run full ``

`` php bin/console boxalino-exporter:run delta ``
