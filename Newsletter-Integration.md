**With the help of the  Boxalino  dynamic/real-time recommendations, you can create recommendation templates (ex: for products, blogs, other content) in your own Shopware6 setup.**

The templates, part of your Integration Layer, are linked to a route (ex: boxalino/newsletter/product/_language_/_id_):

_The Newsletter Integration code samples are found in the tag 2.5.3_
A sample of these guidelines is used on our QA server: http://auto-qa.bx-cloud.com/Newsletter/

## Steps
#### Prepare the template (preview) for the image 

This template is based of the default Shopware6 theme template.
https://github.com/boxalino/rtux-integration-shopware/blob/2.5.3/src/Resources/views/storefront/narrative/element/cms-element-product-newsletter.html.twig


#### Create a controller
1. Define it as a service

https://github.com/boxalino/rtux-integration-shopware/blob/2.5.3/src/Resources/config/services/api/newsletter.xml

2. The controller action itself (ex: boxalino/newsletter/product/_language_/_id_) will make use the template created.
It should receive the product ID and the language of the preview as parameters.

https://github.com/boxalino/rtux-integration-shopware/blob/2.5.3/src/Storefront/Controller/NewsletterController.php

3. Test the displayed view

Check the bellow link:

https://convert.bx-cloud.com/img/stream?cropWidth=**400**&cropHeight=**655**&source=**http://auto-qa.bx-cloud.com/boxalino/newsletter/product/**

Set the properties _cropWidth_, _cropHeight_ and _source_ values.

#### Share the endpoint with Boxalino
Let us know how to access the product (content) image source. We will configure your newsletter trigger.

## More documentation

The newsletter integration in your emails is described in the confluence documentation:
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/196640773/Newsletter+Image+Redirect+URLs

### The convert endpoint is documented [on confluence as well](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/678625281/Boxalino+Convert+Endpoint#About-the-CONVERT-endpoint). Use this for deeper understanding of the service and other testing/debugging options.

### Rules for the **newsletter** widget in _Individualize_ WPO

`[{"id":0,"useCaseModelSource":"library","useCaseModelId":148,"useCaseModelVersion":1,"useCaseModelSubVersion":1,"name":"rest_img","order":"0","orGroup":null,"fromIndex":-1,"toIndex":-1,"maxWeight":null,"variant":"","scope":"local","overwriteLevel":1,"overwriteLabel":[null],"globalTargetTags":[null],"active":true,"parameters":[{"name":"finalFieldName","value":{"format":"StringParameterValue","value":"rest_img"},"scope":"global","startval":{},"schema":""},{"name":"field","value":{"format":"FieldParameterValue","value":"products_group_id"},"scope":"global"},{"name":"prefix","value":{"format":"StringParameterValue","value":"https://convert.bx-cloud.com/img/stream?cropWidth=400&cropHeight=655&source=http://auto-qa.bx-cloud.com/boxalino/newsletter/product/"},"scope":"global","startval":{},"schema":""},{"name":"midfix","value":{"format":"StringParameterValue","value":"/"},"scope":"global","startval":{},"schema":""},{"name":"postfix","value":{"format":"StringParameterValue","value":""},"scope":"global","startval":{},"schema":""},{"name":"normalizeForFieldName","value":{"format":"BooleanParameterValue","value":false},"scope":"global"},{"name":"group","value":{"format":"StringParameterValue","value":"transaction"},"scope":"global","startval":{},"schema":""},{"name":"useHitIdAsIndex","value":{"format":"BooleanParameterValue","value":false},"scope":"global"}],"segmentationIds":null,"segmentationUniqueKeys":[],"CPOInitiativeId":null,"notes":null,"options":{"status":null,"includeWidgets":null,"excludeWidgets":null,"allWidgets":null,"conditionalSegments":null,"conditionalProductSelections":null,"ordering":null,"parameters":[{"name":"system","values":["false"]}],"allLinkedAccounts":null,"accounts":null},"icons":{"strategy":{"value":"cpo_marketing.png","tooltip":"MARKETING OPTIMIZATION"},"level":{"value":"L1","tooltip":"LEVEL 1 - ALIGN MARCOM"},"initiative":{"value":"fa-folder","tooltip":"EFFECTIVE BANNER PROMOTION FOR E-MAIL ACTIVITIES"},"character":{"value":"fa-thumb-tack","tooltip":"PROFILER: Provide to other Use Cases (or in the response data) with aggregated or predicted data (e.t: last purchase date, predicted favourite brand, etc.)"},"mode":{"label":"UP","value":"up-color","tooltip":"USE-CASE PARAMETRIZATION: Defined values and attributes of Use Cases configuring the desired business rules"}},"sections":[{"id":"main","label":"Values","active":true},{"id":"advanced","label":"Advanced","active":false}],"status":false,"isSelected":true},{"id":1,"useCaseModelSource":"library","useCaseModelId":148,"useCaseModelVersion":1,"useCaseModelSubVersion":1,"name":"rest_redirect","order":"1","orGroup":null,"fromIndex":-1,"toIndex":-1,"maxWeight":null,"variant":"","scope":"local","overwriteLevel":1,"overwriteLabel":null,"globalTargetTags":null,"active":true,"parameters":[{"name":"finalFieldName","value":{"format":"StringParameterValue","value":"rest_redirect"},"scope":"global","startval":{},"schema":""},{"name":"field","value":{"format":"FieldParameterValue","value":"products_seo_url"},"scope":"global"},{"name":"prefix","value":{"format":"StringParameterValue","value":"http://auto-qa.bx-cloud.com/"},"scope":"global","startval":{},"schema":""},{"name":"midfix","value":{"format":"StringParameterValue","value":null},"scope":"global","startval":{},"schema":""},{"name":"postfix","value":{"format":"StringParameterValue","value":null},"scope":"global","startval":{},"schema":""},{"name":"normalizeForFieldName","value":{"format":"BooleanParameterValue","value":false},"scope":"global"},{"name":"group","value":{"format":"StringParameterValue","value":"transaction"},"scope":"global","startval":{},"schema":""},{"name":"useHitIdAsIndex","value":{"format":"BooleanParameterValue","value":false},"scope":"global"}],"segmentationIds":null,"segmentationUniqueKeys":[],"CPOInitiativeId":null,"notes":null,"options":{"status":null,"includeWidgets":null,"excludeWidgets":null,"allWidgets":null,"conditionalSegments":null,"conditionalProductSelections":null,"ordering":null,"parameters":[{"name":"system","values":["false"]}],"allLinkedAccounts":null,"accounts":null},"icons":{"strategy":{"value":"cpo_marketing.png","tooltip":"MARKETING OPTIMIZATION"},"level":{"value":"L1","tooltip":"LEVEL 1 - ALIGN MARCOM"},"initiative":{"value":"fa-folder","tooltip":"EFFECTIVE BANNER PROMOTION FOR E-MAIL ACTIVITIES"},"character":{"value":"fa-thumb-tack","tooltip":"PROFILER: Provide to other Use Cases (or in the response data) with aggregated or predicted data (e.t: last purchase date, predicted favourite brand, etc.)"},"mode":{"label":"UP","value":"up-color","tooltip":"USE-CASE PARAMETRIZATION: Defined values and attributes of Use Cases configuring the desired business rules"}},"sections":[{"id":"main","label":"Values","active":true},{"id":"advanced","label":"Advanced","active":false}],"status":true,"isSelected":true},{"id":2,"useCaseModelSource":"library","useCaseModelId":144,"useCaseModelVersion":1,"useCaseModelSubVersion":1,"name":"Add Return Fields (simple)","order":"0","orGroup":null,"fromIndex":-1,"toIndex":-1,"maxWeight":null,"variant":"","scope":"local","overwriteLevel":1,"overwriteLabel":[null],"globalTargetTags":[null],"active":true,"parameters":[{"name":"fields","value":{"format":"StringParameterValues","values":"rest_img,rest_redirect,products_seo_url,products_group_id,id"},"scope":"global"}],"segmentationIds":null,"segmentationUniqueKeys":[],"CPOInitiativeId":null,"notes":null,"options":{"status":null,"includeWidgets":null,"excludeWidgets":null,"allWidgets":null,"conditionalSegments":null,"conditionalProductSelections":null,"ordering":null,"parameters":[{"name":"system","values":["false"]}],"allLinkedAccounts":null,"accounts":null},"icons":{"strategy":{"value":"cpo_sales.png","tooltip":"SALES OPTIMIZATION"},"level":{"value":"L1","tooltip":"LEVEL 1 - ONLINE CONVERSIONS"},"initiative":{"value":"fa-folder","tooltip":"RELEVANT SOFT-CRITERIA"},"character":{"value":"fa-sort-amount-asc","tooltip":"RANKER: Promote products based on a numeric attribute value (e.g: boost the products based on sales count)"},"mode":{"label":"UP","value":"up-color","tooltip":"USE-CASE PARAMETRIZATION: Defined values and attributes of Use Cases configuring the desired business rules"}},"sections":[{"id":"main","label":"Values","active":true}],"status":false,"isSelected":true}]`


