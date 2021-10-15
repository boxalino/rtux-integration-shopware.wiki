Replacing the PDP cross-sell recommendations with an AJAX-loaded block.

### 1. Set the 'isAjax' mode on the PDP Subscriber
In case you have integrated the PDP recommendations following the [_standard Shopware6 flow - server-side_][https://github.com/boxalino/rtux-integration-shopware/wiki/PDP-Context-%28crosssell%29], update the "isAjax" property.

### 2. Create the ApiCrosssellingAjaxLoader Page

### 3. Create the PdpController
It will be used for making the API request, building the page content and rendering the storefront

### 4. Create the narrative tabs.html.twig template
It is based off the original template

### 5. Theme template updates
`Review the other template updates from [PDP cross-sell steps](https://github.com/boxalino/rtux-integration-shopware/wiki/PDP-Context-(crosssell)#4-template-updates)`
Update the vendor/shopware/platform/src/Storefront/Resources/views/storefront/page/product-detail/cross-selling/tabs.html.twig template with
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

### 6. Create the JS plugin