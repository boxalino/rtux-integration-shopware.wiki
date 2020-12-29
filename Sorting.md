In order for the API request to happen, the [ApiSortingModelInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Content/Listing/ApiSortingModelInterface.php) dependency that has to be declared.

## About 
The ApiSortingModelInterface is used:

1.  in the [API RequestTransformer](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/RequestTransformerAbstract.php#L275) in order to set/validate the sorting rule for the request.
2. for the [Sorting model](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Listing/ApiSortingModel.php), that manages the sorting options available on the store frontend.

In the framework repository is provided the structure which is used:
1. [ApiSorting model](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Listing/ApiSortingModel.php)

  * it is used as a **"model"** property on the **sorting** Boxalino Layout Block.
  * it coverts the accessor for _bx-sort_, which has access to active sort and the sorting options

## Integration

1. Declare the [ApiSortingModelInterface preference](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L23) 
2. Identify the desired frontend sorting options ((the presented are the default Shopware6 sorting fields) (https://github.com/shopware/platform/blob/v6.3.2.0/src/Core/Content/DependencyInjection/product.xml#L195) 

> Check the proper rtux-integration-shopware tag matching your Shopware6 version as described here https://github.com/boxalino/rtux-integration-shopware/wiki/CHANGELOG#shopware-versions

3. Identify the Boxalino fields required for as data-source
4. [Add the sorting options as arguments](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L30) to the model.

> If you check the _sorting_ layout block from the JSON samples, it will use the ApiSortingModel as a model for the element.


In case your setup handles more/other sorting options:
1. Follow the Shopware6 documentation on how to declare new sorting fields (ex: https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L40 )
2. Declare new fields to the collection by updating the XML (ex: https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/page.xml#L35)


> The Sorting integration might change throught Shopware6 versions used in your project. This can be adapted in the Integration Layer.