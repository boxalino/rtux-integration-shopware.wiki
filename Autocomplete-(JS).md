**Please be aware that there have to be designed Layout Blocks in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Make sure there is a narrative linked to the widget "autocomplete"**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

The guidelines follow a default Shopware6 autocomplete view/response.

## Steps
### 1. Extend the base.html.twig and add the configuration for the JS (when custom autocomplete parameters required)

If no other (custom) configurations are needed, the data set on Storefront for the TrackerSubscriber can be used.
https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/views/storefront/component/analytics.html.twig#L7

Copy the [the extended header/search template](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/layout/header/search.html.twig)

Depending on your autocomplete design, other configurations can be set which then you can use in the Vue JS plugin.

### 2. Set the return fields for autocomplete (if missing)
Autocomplete acts as a "search" sub-request so it does not have a widget of it`s own in Boxalino Intelligence Admin.
By default, only the product ID will be part of the response. 
In order to change that, you have to add an optimization strategy to the *search* widget.

    1. Open the "search" widget in Boxalino Intelligence Admin
    2. Add the use-case: "Add return fields (simple)"
    3. Write the fields required for the autocomplete response.
    4. Save & test, save and then publish
Optionally, you can just import the provided JSON for _optimization strategy_ in the search widget.

### 3. Extend the Shopware "SearchWidget" JS by rewriting the _suggest(value)_ function
The sample JS plugin can be found here:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/app/storefront/src/rtux-autocomplete/rtux-autocomplete.plugin.js

As seen in [js plugin](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/app/storefront/src/rtux-autocomplete/rtux-autocomplete.plugin.js#L64),
the following parameters are custom for your integration:
   1. number of textual suggestions  
   2. flag to highlight matching search term in the textual suggestion 
   3. html markup for textual suggestion highlight start 
   4. html markup for textual suggestion highlight end
   5. the products group-by field
   6. number of products

It makes use of the [rtux-shopware plugin RtuxApiHelper](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/app/storefront/src/rtux-api/rtux-api.helper.js) to create the API request JSON

### 4. Create the render helper for the visual elements segments
Because it is a JS integration, the visual element "template" will be rendered via JS (functions or elements, per your choice)

A JS render helper can be as simple as the sample provided
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/app/storefront/src/rtux-autocomplete/rtux-autocomplete.helper.js

To keep the order of the autocomplete response elements (products list, suggestion list, see all) detached from the technical integration,
a property [*callback*](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/app/storefront/src/rtux-autocomplete/rtux-autocomplete.helper.js#L55) has been set on the **visual elements** which dictates to the wrapper what template to render.

_Like any other part of the integration repository - it is subject to integrator`s choice of strategy. The JS render helper and plugin can be extended to support the display of additional content (blog posts, links to categories, etc)_

### 5. Register the API autocomplete plugin
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/app/storefront/src/main.js#L7

### 6. Build the theme
``./psh.phar storefront:build``

### 7. (Optional) Create a server-fallback (via Boxalino)
Please check the guidelines for the [Autocomplete (Server Fallback)](https://github.com/boxalino/rtux-integration-shopware/wiki/Autocomplete-(Server-Fallback))

## Layout Blocks JSON
`[
    {
        "id": 774,
        "uniqueKey": "autocomplete_text_list",
        "parametersJsonScheme": "{\n  \"title\": \"Autocomplete Text List\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"ac-queries accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "bx-acQueries",
                "values": [
                    "accessor"
                ]
            },
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/suggestion-list.html.twig"
                ]
            },
            {
                "name": "callback",
                "values": [
                    "getSuggestionListHtml"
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
        "id": 775,
        "uniqueKey": "autocomplete_product_list",
        "parametersJsonScheme": "{\n  \"title\": \"Label\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        }\n      }\n    },\n    \"see_all_label\": {\n      \"type\": \"object\",\n      \"title\": \"See all link label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in English\"\n        }\n      }\n    },\n    \"see_all_link\": {\n      \"type\": \"object\",\n      \"title\": \"See all link\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in English\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/product-list.html.twig"
                ]
            },
            {
                "name": "callback",
                "values": [
                    "getProductListHtml"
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
        "id": 784,
        "uniqueKey": "autocomplete_text",
        "parametersJsonScheme": "{\n  \"title\": \"Autocomplete text\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/suggestion-text.html.twig"
                ]
            },
            {
                "name": "callback",
                "values": [
                    "getSuggestionItemHtml"
                ]
            },
            {
                "name": "content-resource",
                "values": [
                    "c-r=t"
                ]
            },
            {
                "name": "bx-acQuery",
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
        "id": 785,
        "uniqueKey": "autocomplete_product",
        "parametersJsonScheme": "{\n  \"title\": \"Product\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/product-item.html.twig"
                ]
            },
            {
                "name": "callback",
                "values": [
                    "getProductItemHtml"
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
        "id": 806,
        "uniqueKey": "autocomplete_see_all",
        "parametersJsonScheme": "{\n  \"title\": \"Text with Link\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        }\n      }\n    },\n    \"term\": {\n      \"type\": \"string\",\n      \"title\": \"Search Term\"\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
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
                "name": "callback",
                "values": [
                    "getSeeAllHtml"
                ]
            },
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/see-all.html.twig"
                ]
            },
            {
                "name": "bx-hitCounts",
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
        "id": 807,
        "uniqueKey": "autocomplete_wrapper",
        "parametersJsonScheme": "{\n  \"title\": \"Autocomplete Wrapper\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"ac-queries accessor (typically leave empty)\"\n    }\n  }\n}",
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
                "name": "callback",
                "values": [
                    "getWrapperHtml"
                ]
            },
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/search-suggest.html.twig"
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


## Narrative Layout JSON
`[
    {
        "id": 729,
        "status": null,
        "uniqueKey": "autocomplete",
        "aliases": null,
        "widgets": [
            "autocomplete"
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
                                        "visualElementModelUniqueKey": "autocomplete_wrapper",
                                        "label": "Autocomplete",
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
                                                            "visualElementModelUniqueKey": "autocomplete_text_list",
                                                            "label": "Suggestions List",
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
                                                                                "visualElementModelUniqueKey": "autocomplete_text",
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
                                                            "visualElementModelUniqueKey": "autocomplete_product_list",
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
                                                                                "visualElementModelUniqueKey": "autocomplete_product",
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
                                                            "visualElementModelUniqueKey": "autocomplete_see_all",
                                                            "label": "See all link",
                                                            "parameters": [
                                                                {
                                                                    "name": "title",
                                                                    "values": [
                                                                        "{\"de\":\"\",\"en\":\"\"}"
                                                                    ]
                                                                },
                                                                {
                                                                    "name": "term",
                                                                    "values": [
                                                                        "$.requests[0].searchQuery^"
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
                    ],
                    "parameters": null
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

## Optimization strategy (add return fields)
`[
    {
        "id": 0,
        "useCaseModelSource": "library",
        "useCaseModelId": 144,
        "useCaseModelVersion": 1,
        "useCaseModelSubVersion": 1,
        "name": "Add Return Fields (simple)",
        "order": "0",
        "orGroup": null,
        "fromIndex": -1,
        "toIndex": -1,
        "maxWeight": null,
        "variant": "",
        "scope": "local",
        "overwriteLevel": 1,
        "overwriteLabel": [
            null
        ],
        "globalTargetTags": [
            null
        ],
        "active": true,
        "parameters": [
            {
                "name": "fields",
                "value": {
                    "format": "StringParameterValues",
                    "values": "title,discountedPrice,products_seo_url,products_image,products_group_id"
                },
                "scope": "global"
            }
        ],
        "segmentationIds": null,
        "segmentationUniqueKeys": [],
        "CPOInitiativeId": null,
        "notes": null,
        "options": {
            "status": null,
            "includeWidgets": null,
            "excludeWidgets": null,
            "allWidgets": null,
            "conditionalSegments": null,
            "conditionalProductSelections": null,
            "ordering": null,
            "parameters": [
                {
                    "name": "system",
                    "values": [
                        "false"
                    ]
                }
            ],
            "allLinkedAccounts": null,
            "accounts": null
        },
        "icons": {
            "strategy": {
                "value": "cpo_sales.png",
                "tooltip": "SALES OPTIMIZATION"
            },
            "level": {
                "value": "L1",
                "tooltip": "LEVEL 1 - ONLINE CONVERSIONS"
            },
            "initiative": {
                "value": "fa-folder",
                "tooltip": "RELEVANT SOFT-CRITERIA"
            },
            "character": {
                "value": "fa-sort-amount-asc",
                "tooltip": "RANKER: Promote products based on a numeric attribute value (e.g: boost the products based on sales count)"
            },
            "mode": {
                "label": "UP",
                "value": "up-color",
                "tooltip": "USE-CASE PARAMETRIZATION: Defined values and attributes of Use Cases configuring the desired business rules"
            }
        },
        "sections": [
            {
                "id": "main",
                "label": "Values",
                "active": true
            }
        ],
        "status": true,
        "isSelected": true
    }
]`