The Instant Update feature is linked to the Shopware6 `Shopware\Core\Content\Product\Events\ProductIndexerEvent` , which will make an _instant update request_ to the provided public service.

## Dependencies
Check the updated dependency for the boxalino/data-integration-shopware6 plugin as displayed in the composer.json https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/composer.json#L30

## Configurations
Check the plugin`s instructions as provided in wiki https://github.com/boxalino/data-integration-shopware6/wiki/Configurations

## Requirements
Currently, the Instant-Update feature will update the data indexes from _stage_.

In order to test the feature, please update the [**RTUX Framework REST API Url**](https://github.com/boxalino/data-integration-shopware6/wiki/Configurations) to point to the **r-st domain**  (ex: https://r-st.bx-cloud.com/narrative/your-boxalino-account/api/1)

> Before testing, please make sure a **full data export is run**. https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392593619/Instant+Update

## Steps

1. Create the service configuration XML, for example [**src/Resources/config/services/exporter/instant-update.xml**](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml)

   * **A**: Declares the service for the [InstantUpdateHandler](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L8) _provided in the data-integration-shopware6 plugin_ 
> The [InstantUpdateHandler](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdateHandler.php) will access the configurations and make the Instant Update request to the public Boxalino service
   
   * **B**: Adds the [event listener](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L15)
> The [ProductSubscriber](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/ProductSubscriber.php) has a dependency on the InstantUpdateHandler which, per Shopware 6 ProductIndexerEvent listeners - **handle** the update request

   * **X**: Declare the [Doc Product Handler](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L21) and add the attribute handlers for the essential properties to be updated: category, stock, pricing, visibility, localized data (title), generic entity properties

   * **Y**: Declare the [Doc Languages Handler](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L49) - it will export the available Sales Channel languages
  
   * **Z**: Declare the [Doc Attribute Values Handler](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L54); for the scope of instant-update feature, will export the categories content

   * **W**: Wraps the elements in the [Integration Handler](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter/instant-update.xml#L63); it builds the structure for the Instant Update documents - products, attribute values & langauges

   * **F-M**: Declares the services which are used for mapping the Data Integration Schema properties to the Shopware 6 attribute names; These services are the ones that will contain the SQL used for creating the data objects.

> The purpose of the Instant Update is to export essential properties which are updated very frequently. For other properties (ex: brand) which does not update within a day - the feature should not be used.

2. Add the service configurations to the main [exporter.xml](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.0/src/Resources/config/services/exporter.xml#L9)


## Updating the Instant Update fields

The fields targeted for the instant-update requests are specific to each project. Howether, in order to keep the process light, please refrain to only updating relevant content which would have an impact on the API response:
1. title (attribute handler - generic for [translation properties](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Translation.php) )
2. stock (attribute handler - specific for [stock](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Stock.php)
3. [price](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Price.php) and [pricing](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Pricing.php)
4. [categories](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Category.php)
5. [visibility](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Visibility.php) (if it is relevant to your project needs)
6. generic [entity properties](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Service/InstantUpdate/Document/Product/Attribute/Entity.php#L151)

Since the integration is part of the client`s _Integration Layer codebase_, the provided attribute handlers can be altered (the SQL) if your Shopware 6 setup has other logic in place.