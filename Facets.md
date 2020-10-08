- Shopware6 facets are ajax-based. The controller action that handles the facets is the *pagelet* function.
- By _default_, Shopware6 does not update facets&search page title on pagelet, only the content within *cmsProductListingSelector*
(as seen in the vendor/shopware/platform/src/Storefront/Resources/app/storefront/src/plugin/listing/listing.plugin.js, renderResponse action)

In the template samples within this repository, the integrator is presented with a strategy to also re-render the facets with each ajax call. This will provide the user with the facet options available based on prior selected filters.

### 1. Update facets based on user selected options
In order to integrate this functionality:
1. use the narrative-ajax.json for the narrative structure: it is composed of a single block wrapping the title, facets, products
2. add the [JavaScript files](https://github.com/boxalino/rtux-integration-shopware/tree/master/src/Resources/app/storefront/src/rtux-listing-filter)
> the JS contains more information on what it represents; it is to be updated and maintained within your own repository
3. check out [the filter-panel template](https://github.com/boxalino/rtux-integration-shopware/tree/master/src/Resources/views/storefront/narrative/component/listing/filter-panel.html.twig) for more insight/differences


### 2. Shopware6 default
In order to integrate this strategy:
1. design the narrative layout so that the page title, facets & listing are 3 individual (root) blocks;
2. update [the filter-panel template](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/listing/filter-panel.html.twig) by removing the block *boxalino_filter_panel_container_active* and removing the inline style from the default block