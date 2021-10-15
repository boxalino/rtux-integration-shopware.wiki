Replacing the PDP cross-sell recommendations with an AJAX-loaded block.

## Theme template updates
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