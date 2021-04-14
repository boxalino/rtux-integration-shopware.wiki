**The Shopware6 Data Integration Layer is available as a stand-alone repository & plugin https://github.com/boxalino/data-integration-shopware6**

**The complete documentation is available on the [data-integration-shopware6 wiki page](https://github.com/boxalino/data-integration-shopware6/wiki)**

## Integration Mode
The integration mode refers to the integration strategy:
1. Full    : the full content for the given type and the adjacent documents required for it.
2. Delta   : partial content for the given type, based on the _sync check_ (when was the last sync)
3. Instant : targeted content update (special fields with high impact on real-time response), based on the changed _ids_

## Integration Type
The integration type refers to the content to be synchronized:
1. Product
2. Order
3. User

## CLI Commands
[Full](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Full)
[Delta](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Delta)


### INTEGRATION
Due to the custom nature of the exporter, the used interfaces are to be defined in the **Boxalino integration layer** repository from the project`s codebase.
For a generic out-of-the-box integration, the following aspects are to be configured:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/exporter.xml

More Information on **[Setup for the Data Exporter Layer](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6#Setup-for-the-Data-Exporter-Layer-%5BinlineCard%5D)**

##### Service Update
ANY OF THE DATE INTEGRATION ITEMS CAN BE UPDATED IN THE INTEGRATION PLUGIN BY FOLLOWING [THE SYMFONY DOCUMENTATION on how to decorate services](https://symfony.com/doc/current/service_container/service_decoration.html)

This approach is to be followed when a different integration logic is desired instead of the provided one.

### Setting up scheduled tasks or cron jobs for the export
There are 2 ways to do so:
1. By following the Shopware6 way (with Scheduled Tasks):
    * https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/scheduled-task.xml
    * https://github.com/boxalino/rtux-integration-shopware/tree/3.0.0/src/ScheduledTask/Product

> This repository provides a sample for activating product scheduled task. As an integrator, please replicate if needed for other integration types (user, order, etc)

2. By using the command line call for your project`s server cron jobs:

`` php bin/console boxalino:di:**mode**:**type**``

### More Information
Check the wiki pages from the **Data Integration Layer** repository on:
1. [Full Data Integration](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Full)
2. [Delta Data Integration](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Delta)
3. [Instant Updates](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Instant-Update)
