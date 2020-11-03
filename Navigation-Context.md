**Please be aware that there have to be designed Layout Blocks in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Make sure there is a narrative linked to the widget "navigation"**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

## About
Similar to the [_CMS Context_ integration](https://github.com/boxalino/rtux-integration-shopware/wiki/CMS-Context), the CMS block slot content is being updated with the use of the same observer.

A CMS element is similar to a _listing_ request/context: it can be used with facets as well.

**Create a new Landing Page for the navigation integration layout.**

The narrative CMS block is located in the *block category "Commerce"* , with the name *Boxalino Narrative*.
All properties are declared in the CMS block configuration from your Shopping Experience Layout.
The required properties are marked with a * (star).

In the case of navigation, the layout is presented with a list of facets.
There are 2 ways to integrate the CMS block:
1. with a sidebar (by enabling the _Sidebar Layout_ switch)
2. full-width (without a sidebar)

**In both cases, the Boxalino Narrative CMS block must be added in the *main content section*, not in the "sidebar".**
Optionally, in the sidebar, you can add the "category navigation" element as that one is not part of the Boxalino response.

If you have already followed up the guidelines for the integration of the [CMS Context](https://github.com/boxalino/rtux-integration-shopware/wiki/CMS-Context), please skip steps 1-3.

## Steps
### 1. Create the CMS request context service and declare it as a service
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L8

* the CMS request definition is available via [an interface](https://github.com/boxalino/rtux-shopware/blob/master/src/Service/Api/Request/Definition/ListingRequestDefinitionInterface.php) and has been declared as a service in [BoxalinoRealTimeUserExperienceApi](https://github.com/boxalino/rtux-api-php/blob/master/src/Resources/config/definition.xml#L22) repository

* the **default** CMS request context is done by extending the [context abstract provided in the Framework](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/CmsContextAbstract.php)
(check [integration CMS context definition class](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Framework/Request/Context/Cms.php))

> the [CmsContextAbstract](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/CmsContextAbstract.php#L26), unlike other context bases, adds some new parameters to the request - navigation id & sidebar parameters to the request
> it also adds the filters&facets as configured in the CMS block in your layout
> this is used in the narrative structure in order to adapt the response structure to your own Shopware6 configuration

### 2. Declare a service for the ApiCmsLoader

Shopware works with the concept of PageContentLoader, so there is one provided for the framework: 
https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCmsLoader.php

This content loader has to be declared as a service:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L18

The CMS definition request from step#1 must be declared via a setter injection with "setApiContext"
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L21

The ApiCmsLoader will return a _page_ per Shopware6 CMS elements standard.
In the BoxalinoRealTimeUserExperience plugin, the [ApiCmsModel](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCmsLoader.php#L30) has been [declared as a preference for the requested API interface](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api.xml#L22)


> The context ApiCmsLoader is being used to read the configuration of the CMS block, make the request to Boxalino API and structure the response
> the ApiCmsLoader has a list of additional functions meant to support the integrator in extending the functionalities of the subscriber
> for ex: the [*createSectionFrom*](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCmsLoader.php#L66) can be used to isolate the root blocks with certain properties;
> these are custom integrations which are not provided by Boxalino, but can be developed by the integrator

### 3. Activate the CMS subscriber (part of BoxalinoRealTimeUserExperience plugin)

In the Framework has been created a [CMS subscriber](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCmsLoaderSubscriber.php).
The subscriber adds CMS content to the Shopware Experience pages  and can be extended in order to alter the provided logic/behavior.

In order to enable it, it has to be declared in your integration repository:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L26

> ApiCmsLoaderSubscriber](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCmsLoaderSubscriber.php) is used to loop through the layout`s sections&blocks and identify the narrative element
> if the Boxalino Narrative CMS Block is configured to add elements to the sidebar, it will [update the sidebar section](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCmsLoaderSubscriber.php#L99)
> A series of helper functions (createCmsSlotEntity, createCmsSlotCollection, createCmsBlockEntity) are provided.
> These functions can be used to further extend the layout with new sections (top, bottom) or new blocks in existing sections

### 4. Templating

The templates are configured in the Layout Blocks definitions. Same layout blocks used for search are used for navigation as well.

### 5. Layout

The **navigation layout** can either have a sidebar or not. Due to that, the narrative layout is **a conditional layout** which depends on the presence of the **request parameter position=sidebar** which is set as it has been defined in the CMS block configuration from your Shopping Experience Layout.

Depending if it`s a sidebar layout or not, **different facets Layout Blocks are being used**. 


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
    },
    {
        "id": 849,
        "uniqueKey": "facets_sidebar",
        "parametersJsonScheme": "{\n  \"title\": \"Wrapper\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"title\" : \"Accessor\"\n    }\n  }\n}",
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
                "name": "position",
                "values": [
                    "left"
                ]
            },
            {
                "name": "content-resource",
                "values": [{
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
                    "c-r=f"
                ]
            },
            {
                "name": "section",
                "values": [
                    "sidebar"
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
                            "visualElementModelUniqueKey": "facets",
                            "label": null,
                            "parameters": [],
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
    }
]`

## Narratives Layout JSON
`[
    {
        "id": 787,
        "status": null,
        "uniqueKey": "navigation",
        "aliases": null,
        "widgets": [
            "navigation"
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
                    "language": "en",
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
                    "language": "en",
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
                            "language": "en",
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
                                                    "visualElementModelUniqueKey": "listing_wrapper",
                                                    "label": "Product Listing",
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
                                                                        "label": "Product Collection",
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
                                                                                            "label": "Dynamic Product",
                                                                                            "parameters": [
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
                                                    "label": "Sidebar facets",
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
                                                                        "label": "Product Collection",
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
                                                                                            "label": "Dynamic Product",
                                                                                            "parameters": [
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
