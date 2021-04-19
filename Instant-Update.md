The Instant Update feature is linked to the Shopware6 `Shopware\Core\Content\Product\Events\ProductIndexerEvent` , which will make an _instant update request_ to the provided public service.

## Dependencies
Check the updated dependency for the boxalino/data-integration-shopware6 plugin as displayed in the composer.json https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/composer.json#L30

## Configurations
Check the plugin`s instructions as provided in wiki https://github.com/boxalino/data-integration-shopware6/wiki/Configurations

## Requirements
Currently, the Instant-Update feature will update the data indexes from _stage_.

In order to test the feature, please update the [**RTUX Framework REST API Url**](https://github.com/boxalino/rtux-shopware/wiki/Configurations#rest-api) to point to the **r-st domain**  (ex: https://r-st.bx-cloud.com/narrative/your-boxalino-account/api/1)

> Before testing, please make sure a **full data export is run**. https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392593619/Instant+Update

## Steps

1. Create the service configuration XML, for example [**src/Resources/config/services/exporter/instant-update.xml**](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-instant.xml)

   * **A**: Declares the service for the [ProductInstantIntegrationHandlerInterface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-instant.xml#L16) _provided in the data-integration-shopware6 plugin_ 
> The [Product Instant IntegrationHandler](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Integration/Product/InstantIntegrationHandler.php) is given the configurations and IDs required for the update. As a content handler will use the generic [DocProductHandlerInterface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-instant.xml#L26), which has the ["allowInstantMode" flag activated](https://github.com/boxalino/data-integration-shopware6/blob/8b940ffaba03facecde967cb768e6c19785d0083/src/Resources/config/product.xml#L321)
   
   * **B**: Adds the [event listener](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-instant.xml#L7)
> The [Product\InstantDataIntegration](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Subscriber/Product/InstantDataIntegration.php) uses the [DiConfigurationInterface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/configuration.xml) and ProductInstantIntegrationHandlerInterface (described above).

>The following dependencies are used:
   * A. The [doc_attribute_value handler interface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/attribute_value.xml#L29) (with the instant mode flag enabled) (required to update the category tree on the product, but you can disable if categories are not of relevance for your instant-update process)
   * B: the [doc_language handler interface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/language.xml#L14)
   * C: the [doc_product handler interface](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product.xml#L57) with the instant mode flag - enabled. The generic DocProductHandlerInterface can be used. The product properties handlers have the instant mode enabled by default.

> The purpose of the Instant Update is to export essential properties which are updated very frequently. For other properties (ex: brand) which does not update within a day - the feature should not be used.

## Updating the Instant Update fields

The fields targeted for the instant-update requests are specific to each project. Howether, in order to keep the process light, please refrain to only updating relevant content which would have an impact on the API response:
1. title (attribute handler - generic for [translation properties](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Translation.php) )
2. stock (attribute handler - specific for [stock](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Stock.php)
3. [price](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Price.php) and [pricing](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Pricing.php)
4. [categories](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Category.php)
5. [visibility](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/Visibility.php) (if it is relevant to your project needs)
6. generic [entity properties](https://github.com/boxalino/data-integration-shopware6/blob/3.0.0/src/Service/Document/Product/Attribute/EntityInstantTrait.php#L22)

Since the integration is part of the client`s _Integration Layer codebase_, the provided attribute handlers can be altered (the SQL) if your Shopware 6 setup has other logic in place.