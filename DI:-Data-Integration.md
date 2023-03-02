**The Shopware6 Data Integration Layer is available as a stand-alone repository & plugin https://github.com/boxalino/data-integration-shopware6**

**The complete documentation is available on the [data-integration-shopware6 wiki page](https://github.com/boxalino/data-integration-shopware6/wiki)**

## Integration Mode
The integration mode refers to the integration strategy:
1. **Full**    : the full content for the given type and the adjacent documents required for it.
2. **Delta**   : partial content for the given type, based on the _sync check_ (when was the last sync)
3. **Instant** : targeted content update (special fields with high impact on real-time response), based on the changed _ids_. **_!!!Requires integration review & test by the client!!!_**

## Integration Type
The integration type refers to the content to be synchronized:
1. Product
2. Order
3. User

For other integration types (blogs, etc) from 3rd party sources, please review the [**Transformer service documentation**](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/662536193/Transformer)


***

## Service Update
**ANY OF THE DATE INTEGRATION ELEMENTS CAN BE UPDATED IN THE INTEGRATION PLUGIN:**
1.  BY FOLLOWING [THE SYMFONY DOCUMENTATION on how to decorate services](https://symfony.com/doc/current/service_container/service_decoration.html)
2. BY CREATING A SERVICE OF IT`S OWN (preferably with the original service as a parent, to be compliant with possible updates) AND add it to the handler (https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/596803624/Data+Integration+Layer#Property-Handler-Options)

This approach is to be followed when a different integration logic is desired instead of the provided one.

**NEW DATA PROVIDERS CAN BE CREATED IN THE INTEGRATION LAYER:**
Adding new property handlers is as simple as:
1. creating a service that reads data from DB and transforms it to a Boxalino Data Structure (the most cases will be to add new dynamic properties in [the typed attributes](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/TypedAttributesTrait.php))
2. updating the configuration XML with the new service https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/596803624/SW6+Data+Integration+DI+Layer#Property-Handler-Options

### Review the data mapping information https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/596803624/Data+Integration+Layer#Data-Mapping

***

## INTEGRATION
Due to the custom nature of the data integration, the used interfaces are to be defined in the **Boxalino Integration layer** repository from the project`s codebase.

For a generic out-of-the-box integration, the following aspects are to be configured:
https://github.com/boxalino/rtux-integration-shopware/tree/3.1.0/src/Resources/config/services/di

More Information on **[Setup for the Data Integration Layer](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6#Setup-for-the-Data-Integration-Layer-%5BinlineCard%5D)**

### Scheduled Task vs Console Command
There are 2 ways to ensure that the full & delta running daily:
1. By following the Shopware6 way (with Scheduled Tasks):
> This repository provides a sample for activating product scheduled task. As an integrator, please replicate if needed for other integration types (user, order, etc)

  * https://github.com/boxalino/rtux-integration-shopware/tree/3.1.0/src/Resources/config/services/di/scheduled-task.xml
  * https://github.com/boxalino/rtux-integration-shopware/tree/3.1.0/src/ScheduledTask/Product

2. By using the command line call for your project`s server cron jobs:

`` php bin/console boxalino:di:full:product``

>The included commands follow the pattern **boxalino:di:_mode_:_type_**

### More Information
Check the wiki pages from the **Data Integration Layer** repository on:
1. [Full Data Integration](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Full)
2. [Delta Data Integration](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Delta)
3. [Instant Updates](https://github.com/boxalino/data-integration-shopware6/wiki/Integration:-Instant-Update)

**For generic integration options reviews and purpose, use the [Integration Strategies confluence page](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies)**

## Requirements
### Product Data Integration
#### Full
One full data integration per day
#### Delta 
One delta per hour or as often as every 5-10-30min (project-based)
>Make sure to review the delta conditions [for products](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/Document/Product/ModeIntegrator.php#L53)
#### Instant (optional)
In case your project is sensitive to data updates (stock, price, categories), activate the instant data updates.

### Order Data Integration
#### Full
One full data integration with the initial setup
#### Delta 
**MINIMUM** One delta per day (to update the order status)
**DESIRED** A delta per hour (if subscribers are active)
>Make sure to review the delta conditions [for orders](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/Document/Order/ModeIntegrator.php#L47)

### User Data Integration
#### Full
One full data integration with the initial setup
#### Delta 
One delta per day (to add new users or update the existing ones)
>Make sure to review the delta conditions [for user](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/Document/User/ModeIntegrator.php#L47)

