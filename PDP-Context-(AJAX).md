Replacing the PDP cross-sell recommendations with an AJAX-loaded block.

> Note the dependency update for [rtux-shopware:3.4.0](https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/composer.json#L27)

## Integration Strategy
This is an extension to the default [PDP crosssell integration guidelines](https://github.com/boxalino/rtux-integration-shopware/wiki/PDP-Context-%28crosssell%29).

- The previous subscriber is required in order to reset the SW6.4 PDP cross-selling elements to an empty collection
- A controller action, a JS plugin and a theme template update are used for the AJAX load of the API-driven recommendations

### 1. Set the 'isAjax' mode on the PDP Subscriber
In case you have integrated the PDP recommendations following the [_standard Shopware6 flow - server-side_][https://github.com/boxalino/rtux-integration-shopware/wiki/PDP-Context-%28crosssell%29], update the "isAjax" property.

https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/config/services/api/crossselling.xml#L18


### 2. Create the ApiCrosssellingAjaxLoader Page

As a base, the default one is used:
https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/config/services/api/crossselling.xml#L38

### 3. Create the PdpController
It will be used for making the API request, building the page content and rendering the storefront.

- controller https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Storefront/Controller/PdpController.php
- service declaration https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/config/services/api/crossselling.xml#L47

### 4. Create the narrative tabs.html.twig template
It is based off the original template
https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/views/storefront/narrative/page/product-detail/cross-selling/tabs.html.twig

### 5. Theme template updates
> Review the other template updates from [PDP cross-sell steps](https://github.com/boxalino/rtux-integration-shopware/wiki/PDP-Context-(crosssell)#4-template-updates)

Update the **vendor/shopware/platform/src/Storefront/Resources/views/storefront/page/product-detail/cross-selling/tabs.html.twig** template with the following new properties.
````
{% set rtuxApiCrossellingOptions = {
        main: page.product.id,
        url : path("frontend.boxalino-api.crosssell"),
        csrfToken: sw_csrf("frontend.boxalino-api.crosssell", {"mode": "token"})
    } %}
    <div class="card card-tabs" data-cross-selling="true"
         data-rtux-crossselling="true"
         data-rtux-crossselling-options='{{ rtuxApiCrossellingOptions|json_encode }}'>
````
 - set the *url* value to your created controller
 - add the rtux-crossselling and rtux-crossselling-options to the HTML element dataset


### 6. Create the JS plugin
- add the plugin JS
https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/app/storefront/src/rtux-crossselling/rtux-crossselling.plugin.js
- declare the use of the plugin JS https://github.com/boxalino/rtux-integration-shopware/blob/3.4.0/src/Resources/app/storefront/src/main.js#L13