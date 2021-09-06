**Please be aware that there have to be designed Layout Blocks in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Make sure there is a narrative linked to the widget "search"**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

_The default Shopware6 search layout is a one-column layout. Coming up soon: search layout with facets on the sidebar_

## The Search Strategy

During a search request, there are 3 available scenarios for a response:
1. there are matches for the search query (or a corrected search query) - a list of products & facets to be displayed
2. there are sub-phrases matches - multiple lists of products to be displayed (per each sub-query match)
3. there are no matches - a list of "noresults" recommendations is returned

Based on the described branches, the **search layout is a conditional layout.**
In the integration guidelines all 3 scenarios are part of the narrative layout.

### Sidebar Layout
By default, the Shopware6 search uses a single-column layout (facets on top, products bellow).
As of [tag 2.1.4](https://github.com/boxalino/rtux-integration-shopware/releases/tag/2.1.4) it is possible to set a sidebar layout by:
1. Adding the [**position:sidebar**](https://github.com/boxalino/rtux-integration-shopware/blob/2.1.4/src/Storefront/Controller/SearchController.php#L73) context paramenter (for both search and ajax/pagelet)
2. Updating the rendered view to a [**index with sidebar - like template**](https://github.com/boxalino/rtux-integration-shopware/blob/2.1.4/src/Storefront/Controller/SearchController.php#L89) (for both search and ajax/pagelet)
3. Update [the right narrative layout](https://github.com/boxalino/rtux-integration-shopware/wiki/Search-Context#narrative-layout-json-ajax-sidebar) 
4. Add the Layout Block for [Sidebar Facets](https://github.com/boxalino/rtux-integration-shopware/wiki/Facets#layout-block-for-sidebar-layout-facets)


**The JSON for AJAX SIDEBAR structure supports the 1column layout as well. The mapping is done based on the position:sidebar request parameter.**

### Listing Elements
For more understanding on the technical aspects of the provided listing structure (sorting, toolbar, facets, etc), check the **Listing wiki on https://github.com/boxalino/rtux-shopware/wiki/Listing**

## Steps

### 1. Create the search request context and declare it as a service
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/search.xml 
(widget name, context, etc)

* the [search request definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/SearchRequestDefinition.php) is a preference for a required interface 
and has been [declared as a service in BoxalinoRealTimeUserExperienceApi](https://github.com/boxalino/rtux-api-php/blob/master/src/Resources/config/definition.xml#L17)

* the [search request context](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Framework/Request/Context/Search.php) is done by extending the [search context abstract provided in the Framework](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api/context.xml#L28) and declaring the abstract functions (root category filter id, visibility, return fields, etc)

The [SearchContextAbstract](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/SearchContextAbstract.php) implements 2 API-specific interfaces: 
1. The [_SearchContextInterface_](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Context/SearchContextInterface.php) : allows to manage the sub-phrases scenario with parameters 
these parameters can be declared when you configure the service in the search.xml
2. The _ListingContextInterface_ : allows the integrator to *addFacets* based on the request. 

> as an integrator, you can either build your own (following the SearchContextAbstract sample) 
> or extend it (it provides generic filters) for each use-case in order to set more filters if desired or other parameters (return fields, etc) 

<i>the Search[Context] will make the API request by using the [RequestTransformer](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/RequestTransformer.php) and adding extra filters per context
</i>

### 2. Declare a service for the **ApiPageLoader**

Shopware6 works with the concept of PageContentLoader, so there is [one provided for the framework](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiPageLoader.php) 

* the content loader is _generic_ and it [has to be declared as a service](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.2/src/Resources/config/services/api/search.xml#L22). 
* the[ Search context](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/search.xml#L8) from step#1 must be declared via a setter injection with ["setApiContext"](https://github.com/boxalino/rtux-integration-shopware/blob/2.5.2/src/Resources/config/services/api/search.xml#L26) 

### 3. Decorate the SearchController with the use of the ApiPageLoader as dependency

Extend the Shopware6 SearchController by making use of the Search ApiPageLoader from step#2
https://github.com/boxalino/rtux-integration-shopware/blob/2.5.2/src/Resources/config/services/api/decorator.xml#L12

> The context ApiPageContentLoader is being used in the controller/cms pages/etc  
  The ApiPageLoader has access to Search[Context] request definition and to the ApiCallService
> The ApiPageLoader makes the call to the Boxalino API
> The response is an [ApiResponsePage](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiPageLoader.php#L60)

### 4. Create the [SearchController](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Storefront/Controller/SearchController.php)

2 functions have to be extended:
1. [search](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Storefront/Controller/SearchController.php#L66) (does the initial search)
2. [pagelet/ajax](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Storefront/Controller/SearchController.php#L133) (does the ajax filtering)

**Make sure to use the proper base template & request parameters for 1column or sidebar layout.**

### 5. Integrate sorting options

Details available on the [Sorting wiki page](https://github.com/boxalino/rtux-integration-shopware/wiki/Sorting)

### 6. Facets

The facets can either be configured:
1.  in [Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin#facets) 
2.  [**by activating the _addStoreFilterablePropertiesToApiRequest_**](https://github.com/boxalino/rtux-integration-shopware/blob/3.2.0/src/Resources/config/services/api/search.xml#L20)

Further technical details available on the [Facets wiki page.](https://github.com/boxalino/rtux-integration-shopware/wiki/Facets)

To have the facet-options updated based on selected fac - import the [**Narratives Layout JSON (ajax)**](https://github.com/boxalino/rtux-integration-shopware/wiki/Search-Context#narrative-layout-json-ajax) content;

To integrate the default Shopware6 strategy - use the [**Narratives Layout JSON (Shopware6 default)**](https://github.com/boxalino/rtux-integration-shopware/wiki/Search-Context#narrative-layout-json-ajax) content;

### 7. Create the templates

We recommend to load a product collection with the use of [the model (declared on the bx-hits Layout Block)](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Listing/ApiEntityCollectionModel.php)
One is provided within the framework and it has been [declared as a service](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api/page.xml#L28)

This will ensure proper price and stock display. 
It is a mock for the Shopware6 SearchEntityResult response type, with all the aggregations provided by Shopware6.

_In the repository are provided sample templates based on the default Shopware6 templates.
These are to be styled and adapted per your project requirements. Boxalino is not providing front-end/template maintenance._

1. minimum adjustments for the [cms-element-product-listing element](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/element/cms-element-product-listing.html.twig) by adding bits of header/wrapper from the search

2. the [listing template](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/product/listing.html.twig) has been minimized and the toolbar (pagination + sorting) have been removed (as they`re loaded as individual blocks within the loop)

3. the [product item template](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/product/card/box.html.twig) has few adjustments (an extra div), otherwise - due to the load of the item from a collection - no other adjustment needed

4. the [filter-panel items](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/listing/filter) have been updated to use the response facetValue; check out the [filter-panel.hmtl.twig](https://github.com/boxalino/rtux-integration-shopware/tree/master/src/Resources/views/storefront/narrative/component/listing/filter-panel.html.twig) for the logic on what template is rendered for the items;

More templates for this use-case (sorting, toolbar, pagination, filters, etc):
https://github.com/boxalino/rtux-integration-shopware/tree/master/src/Resources/views/storefront/narrative/component



## Layout Blocks JSON
`[
    {
        "id": 776,
        "uniqueKey": "product_list",
        "parametersJsonScheme": "{\n  \"title\": \"Label\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Title in English\"\n        }\n      }\n    },\n    \"see_all_label\": {\n      \"type\": \"object\",\n      \"title\": \"See all link label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"See all link label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"See all link label in English\"\n        }\n      }\n    },\n    \"see_all_link\": {\n      \"type\": \"object\",\n      \"title\": \"See all link\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"See all link in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"See all link in English\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/product/listing.html.twig"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            },
            {
                "name": "bx-hits",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "model",
                "values": [
                    "boxalino.shopware.content.collection"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 778,
        "uniqueKey": "title",
        "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Title in English\"\n        }\n      }\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/page/search/title.html.twig"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 782,
        "uniqueKey": "search_title",
        "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Normal Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in English\"\n        }\n      }\n    },\n    \"corrected_title\": {\n      \"type\": \"object\",\n      \"title\": \"Corrected Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search titlein English\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/page/search/title.html.twig"
                ]
            },
            {
                "name": "bx-search-title",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 786,
        "uniqueKey": "product",
        "parametersJsonScheme": "{\n  \"title\": \"Product\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"displayMode\": {\n      \"title\": \"Display Mode\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"standard\",\n        \"cover\",\n        \"contain\"\n      ]\n    },\n    \"boxLayout\": {\n      \"title\": \"Layout Type\",\n      \"type\": \"string\",\n      \"enum\": [\n         \"\",\n        \"standard\",\n        \"image\",\n        \"minimal\"\n      ]\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/product/card/box.html.twig"
                ]
            },
            {
                "name": "bx-hit",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 787,
        "uniqueKey": "pagination",
        "parametersJsonScheme": "{\n  \"title\": \"Pagination\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/pagination.html.twig"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            },
            {
                "name": "bx-pagination",
                "values": [
                    "accessor"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 795,
        "uniqueKey": "sorting",
        "parametersJsonScheme": "{\n  \"title\": \"Sorting\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/sorting.html.twig"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            },
            {
                "name": "bx-sort",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "model",
                "values": [
                    "Boxalino\\RealTimeUserExperienceApi\\Framework\\Content\\Listing\\ApiSortingModelInterface"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 798,
        "uniqueKey": "toolbar",
        "parametersJsonScheme": "{\n  \"title\": \"Accessor\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            },
            {
                "name": "bx-hitCounts",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/toolbar.html.twig"
                ]
            }
        ],
        "subRenderings": [
            {
                "parameters": [],
                "rendering": {
                    "contexts": [],
                    "layoutModels": [],
                    "visualElements": [
                        {
                            "visualElementModelUniqueKey": "pagination",
                            "label": null,
                            "parameters": [
                                {
                                    "name": "accessor",
                                    "values": [
                                        ""
                                    ]
                                }
                            ],
                            "visualElement": null,
                            "subRenderings": []
                        },
                        {
                            "visualElementModelUniqueKey": "sorting",
                            "label": null,
                            "parameters": [
                                {
                                    "name": "accessor",
                                    "values": [
                                        ""
                                    ]
                                }
                            ],
                            "visualElement": null,
                            "subRenderings": []
                        }
                    ],
                    "parameters": null
                }
            }
        ],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 799,
        "uniqueKey": "listing_wrapper",
        "parametersJsonScheme": "{\n  \"title\": \"Wrapper\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"title\" : \"Accessor (empty by default)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/element/cms-element-product-listing.html.twig"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=f"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    },
    {
        "id": 848,
        "uniqueKey": "facets",
        "parametersJsonScheme": "",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "bx-facets",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/component/listing/filter-panel.html.twig"
                ]
            },
            {
                "name": "model",
                "values": [
                    "Boxalino\\RealTimeUserExperience\\Framework\\Content\\Listing\\ApiFacetModel"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=f"
                ]
            }
        ],
        "subRenderings": [],
        "route": "visual-elements",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    }
]`

## Narrative Layout JSON (AJAX)
`[
    {
        "id": 782,
        "status": null,
        "uniqueKey": "search-ajax",
        "aliases": null,
        "widgets": [
            "search"
        ],
        "allWidgets": null,
        "parametersJsonScheme": null,
        "seoContent": {
            "title": [
                {
                    "language": "de",
                    "value": ""
                },
                {
                    "language": "fr",
                    "value": ""
                }
            ],
            "metaTags": [],
            "h1": [
                {
                    "language": "de",
                    "value": ""
                },
                {
                    "language": "fr",
                    "value": ""
                }
            ],
            "others": [
                {
                    "name": "breadcrumbs",
                    "value": [
                        {
                            "language": "de",
                            "value": ""
                        },
                        {
                            "language": "fr",
                            "value": ""
                        }
                    ]
                }
            ]
        },
        "contexts": [],
        "layoutModels": null,
        "acts": [
            {
                "parameters": [
                    null
                ],
                "chapter": {
                    "format": "CPOActBranching",
                    "contexts": [
                        {
                            "choiceIds": [],
                            "journeySteps": [],
                            "variantIds": [],
                            "excludedUseCaseIds": [],
                            "languages": [],
                            "queryTexts": [],
                            "emptyQuery": null,
                            "fromIndex": null,
                            "toIndex": null,
                            "contextItems": [],
                            "contextParameters": [],
                            "orContextParameters": null,
                            "checkOtherContextParametersNotSetExclusive": null,
                            "checkOtherContextParametersNotSetList": [],
                            "filters": [],
                            "orFilters": null,
                            "checkOtherFiltersNotSetExclusive": null,
                            "checkOtherFiltersNotSetList": [],
                            "segmentationUniqueKeys": [],
                            "scriptConditions": [
                                {
                                    "expression": "{{template-some_results}}",
                                    "operator": "",
                                    "values": [],
                                    "orCondition": false
                                }
                            ],
                            "orScriptConditions": false
                        }
                    ],
                    "subActs": [
                        {
                            "parameters": [
                                null
                            ],
                            "act": {
                                "format": "CPOActChapter",
                                "contexts": [],
                                "subActs": [],
                                "journeyStepUniqueKeys": null,
                                "callToActions": null,
                                "renderings": [
                                    {
                                        "parameters": [
                                            null
                                        ],
                                        "rendering": {
                                            "contexts": [],
                                            "layoutModels": [],
                                            "visualElements": [
                                                {
                                                    "visualElementModelUniqueKey": "listing_wrapper",
                                                    "label": "Search listing section",
                                                    "parameters": [
                                                        {
                                                            "name": "section",
                                                            "values": [
                                                                ""
                                                            ]
                                                        },
                                                        {
                                                            "name": "accessor",
                                                            "values": [
                                                                ""
                                                            ]
                                                        }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                        {
                                                            "parameters": [
                                                                null
                                                            ],
                                                            "rendering": {
                                                                "contexts": [],
                                                                "layoutModels": [],
                                                                "visualElements": [
                                                                    {
                                                                        "visualElementModelUniqueKey": "search_title",
                                                                        "label": "Search/Corrected search title",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "title",
                                                                                "values": [
                                                                                    "{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "bx_alternate_title",
                                                                                "values": [
                                                                                    "{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "corrected_title",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "facets",
                                                                        "label": "Facets - get updated",
                                                                        "parameters": [],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "toolbar",
                                                                        "label": "Toolbar with sorting&pagination",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "product_list",
                                                                        "label": "Product List",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "title",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "see_all_label",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "see_all_link",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [
                                                                                        {
                                                                                            "visualElementModelUniqueKey": "product",
                                                                                            "label": null,
                                                                                            "parameters": [
                                                                                                {
                                                                                                    "name": "accessor",
                                                                                                    "values": [
                                                                                                        ""
                                                                                                    ]
                                                                                                },
                                                                                                {
                                                                                                    "name": "layout",
                                                                                                    "values": [
                                                                                                        "minimal"
                                                                                                    ]
                                                                                                },
                                                                                                {
                                                                                                    "name": "displayMode",
                                                                                                    "values": [
                                                                                                        "standard"
                                                                                                    ]
                                                                                                },
                                                                                                {
                                                                                                    "name": "boxLayout",
                                                                                                    "values": [
                                                                                                        "standard"
                                                                                                    ]
                                                                                                }
                                                                                            ],
                                                                                            "visualElement": null,
                                                                                            "subRenderings": [
                                                                                                {
                                                                                                    "parameters": [
                                                                                                        null
                                                                                                    ],
                                                                                                    "rendering": {
                                                                                                        "contexts": [],
                                                                                                        "layoutModels": [],
                                                                                                        "visualElements": [],
                                                                                                        "parameters": null
                                                                                                    }
                                                                                                }
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "pagination",
                                                                        "label": "Pagination",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    }
                                                                ],
                                                                "parameters": null
                                                            }
                                                        }
                                                    ]
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    }
                                ],
                                "parameters": null
                            }
                        },
                        {
                            "parameters": null,
                            "act": {
                                "format": "CPOActBranching",
                                "contexts": [
                                    {
                                        "choiceIds": [],
                                        "journeySteps": [],
                                        "variantIds": [],
                                        "excludedUseCaseIds": [],
                                        "languages": [],
                                        "queryTexts": [],
                                        "emptyQuery": null,
                                        "fromIndex": null,
                                        "toIndex": null,
                                        "contextItems": [],
                                        "contextParameters": [],
                                        "orContextParameters": null,
                                        "checkOtherContextParametersNotSetExclusive": null,
                                        "checkOtherContextParametersNotSetList": [],
                                        "filters": [],
                                        "orFilters": null,
                                        "checkOtherFiltersNotSetExclusive": null,
                                        "checkOtherFiltersNotSetList": [],
                                        "segmentationUniqueKeys": [],
                                        "scriptConditions": [
                                            {
                                                "expression": "{{template-sub_phrases}}",
                                                "operator": "",
                                                "values": [],
                                                "orCondition": false
                                            }
                                        ],
                                        "orScriptConditions": false
                                    }
                                ],
                                "subActs": [
                                    {
                                        "parameters": [
                                            null
                                        ],
                                        "act": {
                                            "format": "CPOActChapter",
                                            "contexts": [],
                                            "subActs": [],
                                            "journeyStepUniqueKeys": null,
                                            "callToActions": null,
                                            "renderings": [
                                                {
                                                    "parameters": [
                                                        null
                                                    ],
                                                    "rendering": {
                                                        "contexts": [],
                                                        "layoutModels": [],
                                                        "visualElements": [
                                                            {
                                                                "visualElementModelUniqueKey": "title",
                                                                "label": "Subphrases title",
                                                                "parameters": [
                                                                    {
                                                                        "name": "title",
                                                                        "values": [
                                                                            "{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\"}"
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            },
                                                            {
                                                                "visualElementModelUniqueKey": "listing_wrapper",
                                                                "label": "Subphrases products sections",
                                                                "parameters": [
                                                                    {
                                                                        "name": "accessor",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [
                                                                                {
                                                                                    "visualElementModelUniqueKey": "product_list",
                                                                                    "label": "Subphrase",
                                                                                    "parameters": [
                                                                                        {
                                                                                            "name": "title",
                                                                                            "values": [
                                                                                                "{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_label",
                                                                                            "values": [
                                                                                                "{\"de\":\"sehe alle\",\"en\":\"see all\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_link",
                                                                                            "values": [
                                                                                                "{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "accessor",
                                                                                            "values": [
                                                                                                "sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "visualElement": null,
                                                                                    "subRenderings": [
                                                                                        {
                                                                                            "parameters": [
                                                                                                null
                                                                                            ],
                                                                                            "rendering": {
                                                                                                "contexts": [],
                                                                                                "layoutModels": [],
                                                                                                "visualElements": [
                                                                                                    {
                                                                                                        "visualElementModelUniqueKey": "product",
                                                                                                        "label": "Product box",
                                                                                                        "parameters": [
                                                                                                            {
                                                                                                                "name": "layout",
                                                                                                                "values": [
                                                                                                                    "minimal"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "displayMode",
                                                                                                                "values": [
                                                                                                                    "cover"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "accessor",
                                                                                                                "values": [
                                                                                                                    ""
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "boxLayout",
                                                                                                                "values": [
                                                                                                                    ""
                                                                                                                ]
                                                                                                            }
                                                                                                        ],
                                                                                                        "visualElement": null,
                                                                                                        "subRenderings": [
                                                                                                            {
                                                                                                                "parameters": [
                                                                                                                    null
                                                                                                                ],
                                                                                                                "rendering": {
                                                                                                                    "contexts": [],
                                                                                                                    "layoutModels": [],
                                                                                                                    "visualElements": [],
                                                                                                                    "parameters": null
                                                                                                                }
                                                                                                            }
                                                                                                        ]
                                                                                                    }
                                                                                                ],
                                                                                                "parameters": null
                                                                                            }
                                                                                        }
                                                                                    ]
                                                                                }
                                                                            ],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            }
                                                        ],
                                                        "parameters": null
                                                    }
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    },
                                    {
                                        "parameters": null,
                                        "act": {
                                            "format": "CPOActChapter",
                                            "contexts": [],
                                            "subActs": [],
                                            "journeyStepUniqueKeys": null,
                                            "callToActions": null,
                                            "renderings": [
                                                {
                                                    "parameters": [
                                                        null
                                                    ],
                                                    "rendering": {
                                                        "contexts": [],
                                                        "layoutModels": [],
                                                        "visualElements": [
                                                            {
                                                                "visualElementModelUniqueKey": "title",
                                                                "label": "No results title",
                                                                "parameters": [
                                                                    {
                                                                        "name": "title",
                                                                        "values": [
                                                                            "{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\"}"
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            },
                                                            {
                                                                "visualElementModelUniqueKey": "listing_wrapper",
                                                                "label": "No results products",
                                                                "parameters": [
                                                                    {
                                                                        "name": "accessor",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [
                                                                                {
                                                                                    "visualElementModelUniqueKey": "product_list",
                                                                                    "label": "Products",
                                                                                    "parameters": [
                                                                                        {
                                                                                            "name": "title",
                                                                                            "values": [
                                                                                                "{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_label",
                                                                                            "values": [
                                                                                                "{\"de\":\"\",\"en\":\"\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_link",
                                                                                            "values": [
                                                                                                "{\"de\":\"\",\"en\":\"\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "accessor",
                                                                                            "values": [
                                                                                                "noresults"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "hitCount",
                                                                                            "values": [
                                                                                                "8"
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "visualElement": null,
                                                                                    "subRenderings": [
                                                                                        {
                                                                                            "parameters": [
                                                                                                null
                                                                                            ],
                                                                                            "rendering": {
                                                                                                "contexts": [],
                                                                                                "layoutModels": [],
                                                                                                "visualElements": [
                                                                                                    {
                                                                                                        "visualElementModelUniqueKey": "product",
                                                                                                        "label": "Simple product",
                                                                                                        "parameters": [
                                                                                                            {
                                                                                                                "name": "layout",
                                                                                                                "values": [
                                                                                                                    "standard"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "displayMode",
                                                                                                                "values": [
                                                                                                                    "standard"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "accessor",
                                                                                                                "values": [
                                                                                                                    ""
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "hitCount",
                                                                                                                "values": [
                                                                                                                    "8"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "boxLayout",
                                                                                                                "values": [
                                                                                                                    "image"
                                                                                                                ]
                                                                                                            }
                                                                                                        ],
                                                                                                        "visualElement": null,
                                                                                                        "subRenderings": [
                                                                                                            {
                                                                                                                "parameters": [
                                                                                                                    null
                                                                                                                ],
                                                                                                                "rendering": {
                                                                                                                    "contexts": [],
                                                                                                                    "layoutModels": [],
                                                                                                                    "visualElements": [],
                                                                                                                    "parameters": null
                                                                                                                }
                                                                                                            }
                                                                                                        ]
                                                                                                    }
                                                                                                ],
                                                                                                "parameters": null
                                                                                            }
                                                                                        }
                                                                                    ]
                                                                                }
                                                                            ],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            }
                                                        ],
                                                        "parameters": null
                                                    }
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    }
                                ],
                                "indexesTrue": [
                                    0
                                ],
                                "indexesFalse": [
                                    1
                                ]
                            }
                        }
                    ],
                    "indexesTrue": [
                        0
                    ],
                    "indexesFalse": [
                        1
                    ]
                }
            }
        ],
        "parameters": [],
        "route": "narratives",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    }
]`

## Narrative Layout JSON (AJAX Sidebar)
`[
  {
    "id": 1001,
    "status": null,
    "uniqueKey": "search-ajax-with-sidebar",
    "aliases": null,
    "widgets": [
      "search"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        },
        {
          "language": "fr",
          "value": ""
        },
        {
          "language": "en",
          "value": ""
        },
        {
          "language": "it",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        },
        {
          "language": "fr",
          "value": ""
        },
        {
          "language": "en",
          "value": ""
        },
        {
          "language": "it",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            },
            {
              "language": "fr",
              "value": ""
            },
            {
              "language": "en",
              "value": ""
            },
            {
              "language": "it",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActBranching",
          "contexts": [
            {
              "choiceIds": [],
              "journeySteps": [],
              "variantIds": [],
              "excludedUseCaseIds": [],
              "languages": [],
              "queryTexts": [],
              "emptyQuery": null,
              "fromIndex": null,
              "toIndex": null,
              "contextItems": [],
              "contextParameters": [],
              "orContextParameters": null,
              "checkOtherContextParametersNotSetExclusive": null,
              "checkOtherContextParametersNotSetList": [],
              "filters": [],
              "orFilters": null,
              "checkOtherFiltersNotSetExclusive": null,
              "checkOtherFiltersNotSetList": [],
              "segmentationUniqueKeys": [],
              "scriptConditions": [
                {
                  "expression": "{{template-some_results}}",
                  "operator": "",
                  "values": [],
                  "orCondition": false
                }
              ],
              "orScriptConditions": false
            }
          ],
          "subActs": [
            {
              "parameters": [
                null
              ],
              "act": {
                "format": "CPOActBranching",
                "contexts": [
                  {
                    "choiceIds": [],
                    "journeySteps": [],
                    "variantIds": [],
                    "excludedUseCaseIds": [],
                    "languages": [],
                    "queryTexts": [],
                    "emptyQuery": null,
                    "fromIndex": null,
                    "toIndex": null,
                    "contextItems": [],
                    "contextParameters": [
                      {
                        "name": "position",
                        "values": [
                          "sidebar"
                        ]
                      }
                    ],
                    "orContextParameters": null,
                    "checkOtherContextParametersNotSetExclusive": null,
                    "checkOtherContextParametersNotSetList": [],
                    "filters": [],
                    "orFilters": null,
                    "checkOtherFiltersNotSetExclusive": null,
                    "checkOtherFiltersNotSetList": [],
                    "segmentationUniqueKeys": [],
                    "scriptConditions": [],
                    "orScriptConditions": null
                  }
                ],
                "subActs": [
                  {
                    "parameters": [
                      null
                    ],
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "search_title",
                                "label": "Search/Corrected search title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \",\"fr\":\"Résultats de recherche pour '$.requests[0].searchQuery^' \",\"it\":\"Cerca risultati per '$.requests[0].searchQuery^' \"}"
                                    ]
                                  },
                                  {
                                    "name": "bx_alternate_title",
                                    "values": [
                                      "{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\", \"fr\":\"Résultats de recherche pour '$.responses[0].correctedSearchQuery^' au lieu de '$.requests[0].searchQuery^'\",\"it\":\"Cerca risultati per  '$.responses[0].correctedSearchQuery^' invece di '$.requests[0].searchQuery^'\"}"
                                    ]
                                  },
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  },
                                  {
                                    "name": "corrected_title",
                                    "values": [
                                      "{\"de\":\"\",\"en\":\"\", \"fr\":\"\",\"it\":\"\"}"
                                    ]
                                  },
                                  {
                                    "name": "position",
                                    "values": [
                                      "top"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "listing_wrapper",
                                "label": "Product Listing Wrapper",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "toolbar",
                                          "label": "Toolbar with sorting&pagination",
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "product_list",
                                          "label": "Product List",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_label",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_link",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [
                                                  {
                                                    "visualElementModelUniqueKey": "product",
                                                    "label": null,
                                                    "parameters": [
                                                      {
                                                        "name": "accessor",
                                                        "values": [
                                                          ""
                                                        ]
                                                      },
                                                      {
                                                        "name": "layout",
                                                        "values": [
                                                          "minimal"
                                                        ]
                                                      },
                                                      {
                                                        "name": "displayMode",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      },
                                                      {
                                                        "name": "boxLayout",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                      {
                                                        "parameters": [
                                                          null
                                                        ],
                                                        "rendering": {
                                                          "contexts": [],
                                                          "layoutModels": [],
                                                          "visualElements": [],
                                                          "parameters": null
                                                        }
                                                      }
                                                    ]
                                                  }
                                                ],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "pagination",
                                          "label": "Pagination",
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "facets_sidebar",
                                "label": "Sidebar Facets",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  },
                  {
                    "parameters": null,
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "listing_wrapper",
                                "label": "Search listing section",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "search_title",
                                          "label": "Search/Corrected search title",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \",\"fr\":\"Résultats de recherche pour '$.requests[0].searchQuery^' \",\"it\":\"Cerca risultati per '$.requests[0].searchQuery^' \"}"
                                              ]
                                            },
                                            {
                                              "name": "bx_alternate_title",
                                              "values": [
                                                "{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\", \"fr\":\"Résultats de recherche pour '$.responses[0].correctedSearchQuery^' au lieu de '$.requests[0].searchQuery^'\",\"it\":\"Cerca risultati per  '$.responses[0].correctedSearchQuery^' invece di '$.requests[0].searchQuery^'\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            },
                                            {
                                              "name": "corrected_title",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "facets",
                                          "label": "Facets - get updated",
                                          "parameters": [],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "toolbar",
                                          "label": "Toolbar with sorting&pagination",
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "product_list",
                                          "label": "Product List",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_label",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_link",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [
                                                  {
                                                    "visualElementModelUniqueKey": "product",
                                                    "label": null,
                                                    "parameters": [
                                                      {
                                                        "name": "accessor",
                                                        "values": [
                                                          ""
                                                        ]
                                                      },
                                                      {
                                                        "name": "layout",
                                                        "values": [
                                                          "minimal"
                                                        ]
                                                      },
                                                      {
                                                        "name": "displayMode",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      },
                                                      {
                                                        "name": "boxLayout",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                      {
                                                        "parameters": [
                                                          null
                                                        ],
                                                        "rendering": {
                                                          "contexts": [],
                                                          "layoutModels": [],
                                                          "visualElements": [],
                                                          "parameters": null
                                                        }
                                                      }
                                                    ]
                                                  }
                                                ],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "pagination",
                                          "label": "Pagination",
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  }
                ],
                "indexesTrue": [
                  0
                ],
                "indexesFalse": [
                  1
                ]
              }
            },
            {
              "parameters": null,
              "act": {
                "format": "CPOActBranching",
                "contexts": [
                  {
                    "choiceIds": [],
                    "journeySteps": [],
                    "variantIds": [],
                    "excludedUseCaseIds": [],
                    "languages": [],
                    "queryTexts": [],
                    "emptyQuery": null,
                    "fromIndex": null,
                    "toIndex": null,
                    "contextItems": [],
                    "contextParameters": [],
                    "orContextParameters": null,
                    "checkOtherContextParametersNotSetExclusive": null,
                    "checkOtherContextParametersNotSetList": [],
                    "filters": [],
                    "orFilters": null,
                    "checkOtherFiltersNotSetExclusive": null,
                    "checkOtherFiltersNotSetList": [],
                    "segmentationUniqueKeys": [],
                    "scriptConditions": [
                      {
                        "expression": "{{template-sub_phrases}}",
                        "operator": "",
                        "values": [],
                        "orCondition": false
                      }
                    ],
                    "orScriptConditions": false
                  }
                ],
                "subActs": [
                  {
                    "parameters": [
                      null
                    ],
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "title",
                                "label": "Subphrases title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\",\"fr\":\"Aucun résultat correspondant à '$ .requests [0] .searchQuery ^', mais voici une partie des résultats\",\"it\":\"Nessun risultato corrispondente a '$ .requests [0] .searchQuery ^', ma qui fanno parte dei risultati\"}"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "listing_wrapper",
                                "label": "Subphrases products sections",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "product_list",
                                          "label": "Subphrase",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\", \"fr\":\"{{sub-phrases-queryText}}\",\"it\":\"{{sub-phrases-queryText}}\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_label",
                                              "values": [
                                                "{\"de\":\"sehe alle\",\"en\":\"see all\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_link",
                                              "values": [
                                                "{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\",\"fr\":\"?search={{sub-phrases-queryText}}\",\"it\":\"?search={{sub-phrases-queryText}}\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                "sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [
                                                  {
                                                    "visualElementModelUniqueKey": "product",
                                                    "label": "Product box",
                                                    "parameters": [
                                                      {
                                                        "name": "layout",
                                                        "values": [
                                                          "minimal"
                                                        ]
                                                      },
                                                      {
                                                        "name": "displayMode",
                                                        "values": [
                                                          "cover"
                                                        ]
                                                      },
                                                      {
                                                        "name": "accessor",
                                                        "values": [
                                                          ""
                                                        ]
                                                      },
                                                      {
                                                        "name": "boxLayout",
                                                        "values": [
                                                          ""
                                                        ]
                                                      }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                      {
                                                        "parameters": [
                                                          null
                                                        ],
                                                        "rendering": {
                                                          "contexts": [],
                                                          "layoutModels": [],
                                                          "visualElements": [],
                                                          "parameters": null
                                                        }
                                                      }
                                                    ]
                                                  }
                                                ],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  },
                  {
                    "parameters": null,
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "title",
                                "label": "No results title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\", \"fr\":\"Nous sommes désolés, il n'y a pas de produits pour '$.requests[0].searchQuery^'.\",\"it\":\"Siamo spiacenti, non ci sono prodotti per '$.requests[0].searchQuery^'.\"}"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "listing_wrapper",
                                "label": "No results products",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "product_list",
                                          "label": "Products",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\",\"fr\":\"Tu pourrais l'aimer aussi\",\"it\":\"Potrebbe piacere anche a te\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_label",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_link",
                                              "values": [
                                                "{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                "noresults[hitCount=4]"
                                              ]
                                            },
                                            {
                                              "name": "hitCount",
                                              "values": [
                                                "8"
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [
                                                  {
                                                    "visualElementModelUniqueKey": "product",
                                                    "label": "Simple product",
                                                    "parameters": [
                                                      {
                                                        "name": "layout",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      },
                                                      {
                                                        "name": "displayMode",
                                                        "values": [
                                                          "standard"
                                                        ]
                                                      },
                                                      {
                                                        "name": "accessor",
                                                        "values": [
                                                          ""
                                                        ]
                                                      },
                                                      {
                                                        "name": "hitCount",
                                                        "values": [
                                                          "8"
                                                        ]
                                                      },
                                                      {
                                                        "name": "boxLayout",
                                                        "values": [
                                                          "image"
                                                        ]
                                                      }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                      {
                                                        "parameters": [
                                                          null
                                                        ],
                                                        "rendering": {
                                                          "contexts": [],
                                                          "layoutModels": [],
                                                          "visualElements": [],
                                                          "parameters": null
                                                        }
                                                      }
                                                    ]
                                                  }
                                                ],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  }
                ],
                "indexesTrue": [
                  0
                ],
                "indexesFalse": [
                  1
                ]
              }
            }
          ],
          "indexesTrue": [
            0
          ],
          "indexesFalse": [
            1
          ]
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  }
]`

## Narrative Layout JSON (Shopware6 default)
`[
    {
        "id": 783,
        "status": null,
        "uniqueKey": "search-default",
        "aliases": null,
        "widgets": [
            "search"
        ],
        "allWidgets": null,
        "parametersJsonScheme": null,
        "seoContent": {
            "title": [
                {
                    "language": "de",
                    "value": ""
                },
                {
                    "language": "fr",
                    "value": ""
                }
            ],
            "metaTags": [],
            "h1": [
                {
                    "language": "de",
                    "value": ""
                },
                {
                    "language": "fr",
                    "value": ""
                }
            ],
            "others": [
                {
                    "name": "breadcrumbs",
                    "value": [
                        {
                            "language": "de",
                            "value": ""
                        },
                        {
                            "language": "fr",
                            "value": ""
                        }
                    ]
                }
            ]
        },
        "contexts": [],
        "layoutModels": null,
        "acts": [
            {
                "parameters": [
                    null
                ],
                "chapter": {
                    "format": "CPOActBranching",
                    "contexts": [
                        {
                            "choiceIds": [],
                            "journeySteps": [],
                            "variantIds": [],
                            "excludedUseCaseIds": [],
                            "languages": [],
                            "queryTexts": [],
                            "emptyQuery": null,
                            "fromIndex": null,
                            "toIndex": null,
                            "contextItems": [],
                            "contextParameters": [],
                            "orContextParameters": null,
                            "checkOtherContextParametersNotSetExclusive": null,
                            "checkOtherContextParametersNotSetList": [],
                            "filters": [],
                            "orFilters": null,
                            "checkOtherFiltersNotSetExclusive": null,
                            "checkOtherFiltersNotSetList": [],
                            "segmentationUniqueKeys": [],
                            "scriptConditions": [
                                {
                                    "expression": "{{template-some_results}}",
                                    "operator": "",
                                    "values": [],
                                    "orCondition": false
                                }
                            ],
                            "orScriptConditions": false
                        }
                    ],
                    "subActs": [
                        {
                            "parameters": [
                                null
                            ],
                            "act": {
                                "format": "CPOActChapter",
                                "contexts": [],
                                "subActs": [],
                                "journeyStepUniqueKeys": null,
                                "callToActions": null,
                                "renderings": [
                                    {
                                        "parameters": [
                                            null
                                        ],
                                        "rendering": {
                                            "contexts": [],
                                            "layoutModels": [],
                                            "visualElements": [
                                                {
                                                    "visualElementModelUniqueKey": "search_title",
                                                    "label": "Search/Corrected search title",
                                                    "parameters": [
                                                        {
                                                            "name": "title",
                                                            "values": [
                                                                "{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^'\"}"
                                                            ]
                                                        },
                                                        {
                                                            "name": "bx_alternate_title",
                                                            "values": [
                                                                "{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"
                                                            ]
                                                        },
                                                        {
                                                            "name": "accessor",
                                                            "values": [
                                                                ""
                                                            ]
                                                        }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                        {
                                                            "parameters": [
                                                                null
                                                            ],
                                                            "rendering": {
                                                                "contexts": [],
                                                                "layoutModels": [],
                                                                "visualElements": [],
                                                                "parameters": null
                                                            }
                                                        }
                                                    ]
                                                },
                                                {
                                                    "visualElementModelUniqueKey": "facets",
                                                    "label": "Facets -- do not get updated",
                                                    "parameters": [],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                        {
                                                            "parameters": null,
                                                            "rendering": {
                                                                "contexts": [],
                                                                "layoutModels": [],
                                                                "visualElements": [],
                                                                "parameters": null
                                                            }
                                                        }
                                                    ]
                                                },
                                                {
                                                    "visualElementModelUniqueKey": "listing_wrapper",
                                                    "label": "Search listing section",
                                                    "parameters": [
                                                        {
                                                            "name": "section",
                                                            "values": [
                                                                ""
                                                            ]
                                                        },
                                                        {
                                                            "name": "accessor",
                                                            "values": [
                                                                ""
                                                            ]
                                                        }
                                                    ],
                                                    "visualElement": null,
                                                    "subRenderings": [
                                                        {
                                                            "parameters": [
                                                                null
                                                            ],
                                                            "rendering": {
                                                                "contexts": [],
                                                                "layoutModels": [],
                                                                "visualElements": [
                                                                    {
                                                                        "visualElementModelUniqueKey": "toolbar",
                                                                        "label": "Toolbar with pagination&sorting",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "product_list",
                                                                        "label": "Response product list",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "title",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "see_all_label",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "see_all_link",
                                                                                "values": [
                                                                                    "{\"de\":\"\",\"en\":\"\"}"
                                                                                ]
                                                                            },
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [
                                                                                        {
                                                                                            "visualElementModelUniqueKey": "product",
                                                                                            "label": null,
                                                                                            "parameters": [
                                                                                                {
                                                                                                    "name": "accessor",
                                                                                                    "values": [
                                                                                                        ""
                                                                                                    ]
                                                                                                },
                                                                                                {
                                                                                                    "name": "layout",
                                                                                                    "values": [
                                                                                                        "minimal"
                                                                                                    ]
                                                                                                },
                                                                                                {
                                                                                                    "name": "displayMode",
                                                                                                    "values": [
                                                                                                        "standard"
                                                                                                    ]
                                                                                                }
                                                                                            ],
                                                                                            "visualElement": null,
                                                                                            "subRenderings": [
                                                                                                {
                                                                                                    "parameters": [
                                                                                                        null
                                                                                                    ],
                                                                                                    "rendering": {
                                                                                                        "contexts": [],
                                                                                                        "layoutModels": [],
                                                                                                        "visualElements": [],
                                                                                                        "parameters": null
                                                                                                    }
                                                                                                }
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    },
                                                                    {
                                                                        "visualElementModelUniqueKey": "pagination",
                                                                        "label": "Pagination",
                                                                        "parameters": [
                                                                            {
                                                                                "name": "accessor",
                                                                                "values": [
                                                                                    ""
                                                                                ]
                                                                            }
                                                                        ],
                                                                        "visualElement": null,
                                                                        "subRenderings": [
                                                                            {
                                                                                "parameters": [
                                                                                    null
                                                                                ],
                                                                                "rendering": {
                                                                                    "contexts": [],
                                                                                    "layoutModels": [],
                                                                                    "visualElements": [],
                                                                                    "parameters": null
                                                                                }
                                                                            }
                                                                        ]
                                                                    }
                                                                ],
                                                                "parameters": null
                                                            }
                                                        }
                                                    ]
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    }
                                ],
                                "parameters": null
                            }
                        },
                        {
                            "parameters": null,
                            "act": {
                                "format": "CPOActBranching",
                                "contexts": [
                                    {
                                        "choiceIds": [],
                                        "journeySteps": [],
                                        "variantIds": [],
                                        "excludedUseCaseIds": [],
                                        "languages": [],
                                        "queryTexts": [],
                                        "emptyQuery": null,
                                        "fromIndex": null,
                                        "toIndex": null,
                                        "contextItems": [],
                                        "contextParameters": [],
                                        "orContextParameters": null,
                                        "checkOtherContextParametersNotSetExclusive": null,
                                        "checkOtherContextParametersNotSetList": [],
                                        "filters": [],
                                        "orFilters": null,
                                        "checkOtherFiltersNotSetExclusive": null,
                                        "checkOtherFiltersNotSetList": [],
                                        "segmentationUniqueKeys": [],
                                        "scriptConditions": [
                                            {
                                                "expression": "{{template-sub_phrases}}",
                                                "operator": "",
                                                "values": [],
                                                "orCondition": false
                                            }
                                        ],
                                        "orScriptConditions": false
                                    }
                                ],
                                "subActs": [
                                    {
                                        "parameters": [
                                            null
                                        ],
                                        "act": {
                                            "format": "CPOActChapter",
                                            "contexts": [],
                                            "subActs": [],
                                            "journeyStepUniqueKeys": null,
                                            "callToActions": null,
                                            "renderings": [
                                                {
                                                    "parameters": [
                                                        null
                                                    ],
                                                    "rendering": {
                                                        "contexts": [],
                                                        "layoutModels": [],
                                                        "visualElements": [
                                                            {
                                                                "visualElementModelUniqueKey": "title",
                                                                "label": "Subphrases title",
                                                                "parameters": [
                                                                    {
                                                                        "name": "title",
                                                                        "values": [
                                                                            "{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\"}"
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            },
                                                            {
                                                                "visualElementModelUniqueKey": "listing_wrapper",
                                                                "label": "Subphrases products sections",
                                                                "parameters": [
                                                                    {
                                                                        "name": "section",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    },
                                                                    {
                                                                        "name": "accessor",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [
                                                                                {
                                                                                    "visualElementModelUniqueKey": "product_list",
                                                                                    "label": "Subphrase",
                                                                                    "parameters": [
                                                                                        {
                                                                                            "name": "title",
                                                                                            "values": [
                                                                                                "{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_label",
                                                                                            "values": [
                                                                                                "{\"de\":\"sehe alle\",\"en\":\"see all\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_link",
                                                                                            "values": [
                                                                                                "{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "accessor",
                                                                                            "values": [
                                                                                                "sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "visualElement": null,
                                                                                    "subRenderings": [
                                                                                        {
                                                                                            "parameters": [
                                                                                                null
                                                                                            ],
                                                                                            "rendering": {
                                                                                                "contexts": [],
                                                                                                "layoutModels": [],
                                                                                                "visualElements": [
                                                                                                    {
                                                                                                        "visualElementModelUniqueKey": "product",
                                                                                                        "label": null,
                                                                                                        "parameters": [
                                                                                                            {
                                                                                                                "name": "layout",
                                                                                                                "values": [
                                                                                                                    "minimal"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "displayMode",
                                                                                                                "values": [
                                                                                                                    "cover"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "accessor",
                                                                                                                "values": [
                                                                                                                    ""
                                                                                                                ]
                                                                                                            }
                                                                                                        ],
                                                                                                        "visualElement": null,
                                                                                                        "subRenderings": [
                                                                                                            {
                                                                                                                "parameters": [
                                                                                                                    null
                                                                                                                ],
                                                                                                                "rendering": {
                                                                                                                    "contexts": [],
                                                                                                                    "layoutModels": [],
                                                                                                                    "visualElements": [],
                                                                                                                    "parameters": null
                                                                                                                }
                                                                                                            }
                                                                                                        ]
                                                                                                    }
                                                                                                ],
                                                                                                "parameters": null
                                                                                            }
                                                                                        }
                                                                                    ]
                                                                                }
                                                                            ],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            }
                                                        ],
                                                        "parameters": null
                                                    }
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    },
                                    {
                                        "parameters": null,
                                        "act": {
                                            "format": "CPOActChapter",
                                            "contexts": [],
                                            "subActs": [],
                                            "journeyStepUniqueKeys": null,
                                            "callToActions": null,
                                            "renderings": [
                                                {
                                                    "parameters": [
                                                        null
                                                    ],
                                                    "rendering": {
                                                        "contexts": [],
                                                        "layoutModels": [],
                                                        "visualElements": [
                                                            {
                                                                "visualElementModelUniqueKey": "title",
                                                                "label": "No results title",
                                                                "parameters": [
                                                                    {
                                                                        "name": "title",
                                                                        "values": [
                                                                            "{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\"}"
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            },
                                                            {
                                                                "visualElementModelUniqueKey": "listing_wrapper",
                                                                "label": "No results products",
                                                                "parameters": [
                                                                    {
                                                                        "name": "section",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    },
                                                                    {
                                                                        "name": "accessor",
                                                                        "values": [
                                                                            ""
                                                                        ]
                                                                    }
                                                                ],
                                                                "visualElement": null,
                                                                "subRenderings": [
                                                                    {
                                                                        "parameters": [
                                                                            null
                                                                        ],
                                                                        "rendering": {
                                                                            "contexts": [],
                                                                            "layoutModels": [],
                                                                            "visualElements": [
                                                                                {
                                                                                    "visualElementModelUniqueKey": "product_list",
                                                                                    "label": "Products",
                                                                                    "parameters": [
                                                                                        {
                                                                                            "name": "title",
                                                                                            "values": [
                                                                                                "{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_label",
                                                                                            "values": [
                                                                                                "{\"de\":\"\",\"en\":\"\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "see_all_link",
                                                                                            "values": [
                                                                                                "{\"de\":\"\",\"en\":\"\"}"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "accessor",
                                                                                            "values": [
                                                                                                "noresults"
                                                                                            ]
                                                                                        },
                                                                                        {
                                                                                            "name": "hitCount",
                                                                                            "values": [
                                                                                                "8"
                                                                                            ]
                                                                                        }
                                                                                    ],
                                                                                    "visualElement": null,
                                                                                    "subRenderings": [
                                                                                        {
                                                                                            "parameters": [
                                                                                                null
                                                                                            ],
                                                                                            "rendering": {
                                                                                                "contexts": [],
                                                                                                "layoutModels": [],
                                                                                                "visualElements": [
                                                                                                    {
                                                                                                        "visualElementModelUniqueKey": "product",
                                                                                                        "label": null,
                                                                                                        "parameters": [
                                                                                                            {
                                                                                                                "name": "layout",
                                                                                                                "values": [
                                                                                                                    "standard"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "displayMode",
                                                                                                                "values": [
                                                                                                                    "standard"
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "accessor",
                                                                                                                "values": [
                                                                                                                    ""
                                                                                                                ]
                                                                                                            },
                                                                                                            {
                                                                                                                "name": "hitCount",
                                                                                                                "values": [
                                                                                                                    "8"
                                                                                                                ]
                                                                                                            }
                                                                                                        ],
                                                                                                        "visualElement": null,
                                                                                                        "subRenderings": [
                                                                                                            {
                                                                                                                "parameters": [
                                                                                                                    null
                                                                                                                ],
                                                                                                                "rendering": {
                                                                                                                    "contexts": [],
                                                                                                                    "layoutModels": [],
                                                                                                                    "visualElements": [],
                                                                                                                    "parameters": null
                                                                                                                }
                                                                                                            }
                                                                                                        ]
                                                                                                    }
                                                                                                ],
                                                                                                "parameters": null
                                                                                            }
                                                                                        }
                                                                                    ]
                                                                                }
                                                                            ],
                                                                            "parameters": null
                                                                        }
                                                                    }
                                                                ]
                                                            }
                                                        ],
                                                        "parameters": null
                                                    }
                                                }
                                            ],
                                            "parameters": null
                                        }
                                    }
                                ],
                                "indexesTrue": [
                                    0
                                ],
                                "indexesFalse": [
                                    1
                                ]
                            }
                        }
                    ],
                    "indexesTrue": [
                        0
                    ],
                    "indexesFalse": [
                        1
                    ]
                }
            }
        ],
        "parameters": [],
        "route": "narratives",
        "reqParams": null,
        "$fromServer": true,
        "parentResource": null,
        "restangularCollection": false,
        "isSelected": true
    }
]`
