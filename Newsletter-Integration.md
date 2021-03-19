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

#### Share the endpoint with Boxalino
Let us know how to access the product (content) image source. We will configure your newsletter trigger.

## More documentation
The newsletter integration in your emails is described in the confluence documentation:
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/196640773/Newsletter+Image+Redirect+URLs