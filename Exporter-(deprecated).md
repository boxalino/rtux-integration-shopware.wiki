**The Shopware6 exporter is available as a stand-alone repository & plugin https://github.com/boxalino/exporter-shopware6**

**The complete documentation is available on the [exporter-shopware6 wiki page](https://github.com/boxalino/exporter-shopware6/wiki)**

A command line call is also available
https://github.com/boxalino/exporter-shopware6/blob/master/src/Service/ExporterCommand.php
and must be part of your Integration Layer repository (as seen here https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L36 )

The exporter creates CSV for every Shopware _component_ as configured in your plugin administration view:
1. products : with adjacent items (categories, description, price, visibility, properties, etc)
2. customers
3. transactions

### INTEGRATION
Due to the custom nature of the exporter, the used interfaces are to be defined in the **Boxalino integration layer** repository from the project`s codebase.
For a generic out-of-the-box integration, the following aspects are to be configured:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml

More Information on **[Setup for the Data Exporter Layer](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6#Setup-for-the-Data-Exporter-Layer-%5BinlineCard%5D)**

##### Updating exporter segments
ANY OF THE EXPORTER ITEMS CAN BE UPDATED IN THE INTEGRATION PLUGIN BY FOLLOWING [THE SYMFONY DOCUMENTATION on how to decorate services](https://symfony.com/doc/current/service_container/service_decoration.html)

This approach is to be followed when a different export logic is desired instead of the provided one.

### Setting up scheduled tasks or cron jobs for the export
There are 2 ways to do so:
1. By following the Shopware6 way (with Scheduled Tasks):
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L30
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml#L35
    * https://github.com/boxalino/rtux-integration-shopware/blob/master/src/ScheduledTask
2. By using the command line call for your project`s server cron jobs:

`` php bin/console boxalino-exporter:run full <account name>``

`` php bin/console boxalino-exporter:run delta <account name>``


### More Information
Check the wiki pages from the **Data Exporter Layer** repository on:
1. [Full Data Sync](https://github.com/boxalino/exporter-shopware6/wiki/Full-data-sync)
2. [Delta Data Sync](https://github.com/boxalino/exporter-shopware6/wiki/Delta-data-sync)
