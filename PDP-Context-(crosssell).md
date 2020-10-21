**Please be aware that there have to be designed Layout Blocks in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Make sure there is a narrative linked to one of the PDP widgets.**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

The default cross-selling integration is done by rewriting the cross-selling structures present in Shopware6.
You can configure the service to set all your existing cross-selling rules as context parameters via the use of the [_setConfiguredProductsAsContextParameters_ method](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L17)

**No template requires adjustments for this integration**

## Steps
 ### 1. Declare a service for the cross-selling definition request 
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml 
(widget name, context, etc)

* the cross-selling context uses the [ItemRequestDefintionInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/ItemRequestDefinitionInterface.php) as a base; this is declared as a service in BoxalinoRealTimeUserExperienceApi

* the **default** [cross-selling request context](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Framework/Request/Context/CrossSelling.php) is done by extending [the context abstract](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api/context.xml#L13) provided in the Framework 

> as an integrator, you can either build your own cross-selling request context (following the sample and interfaces requirements)  
> or extend it (it provides generic filters) for each use-case in order to set more filters if desired or other parameters (return fields, group by field, etc) 

<i>the CrossSelling[Context] makes the request with the use of the [RequestTransformer](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/RequestTransformer.php). 
Within the [Cross-selling Context](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/ItemContextAbstract.php) are set the parameters and filters required for your setup
</i>

### 2. Declare a service for the ApiCrossSellingLoader

Following the sample of CrossSellingPageLoader from Shopware6, a similar construct has been design to retrieve the data from the API.
https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCrossSellingLoader.php

The [**cross-selling request context**](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L8) is added to the **generic cross-selling loader** via the [settter injection "setApiContext"](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L24 )


### 3. Activate the [Cross-selling subscriber (part of BoxalinoRealTimeUserExperience plugin)](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCrossSellingLoaderSubscriber.php)

https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L30


> The context ApiCrossSellingLoader is used to make the request to Boxalino API, creates a collection of products
>and follows the Shopware6 strategy to create CrossSellingElements

### 4. Template Updates

**In order for the Narrative JS tracker to efficiently track user activities (scroll, impressions, clicks), certain [HTML markups](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716641/JS+Tracker+API#Narrative-HTML-markup-requirements) must be added to the Shopware6 templates.**

samples:
* https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/product/card/box.html.twig#L11
* https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/component/product/listing-collection.html.twig#L12

### 5. Layout
For the cross-selling context on a product detail page - the default Shopware6 template is used.
The API returns list of product IDs for every widget declared in the narrative layout (ex: related, similar, accessories, complementary).

### Layout Blocks JSON
`[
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
        "id": 820,
        "uniqueKey": "cross-selling",
        "parametersJsonScheme": "{\n  \"title\": \"Cross-selling\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"name\": {\n      \"type\": \"object\",\n      \"title\": \"Name\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Name in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Name in English\"\n        }\n      }\n    },\n    \"type\": {\n      \"type\": \"string\",\n      \"title\": \"Cross-selling Type\"\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty except for main type)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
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


### Narratives JSON
`[
    {
        "id": 763,
        "status": null,
        "uniqueKey": "cross-selling",
        "aliases": null,
        "widgets": [
            "accessories"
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
                    "value": "Cross-selling on PDP"
                },
                {
                    "language": "fr",
                    "value": "Cross-selling on PDP"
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
                                        "visualElementModelUniqueKey": "cross-selling",
                                        "label": "Accessories",
                                        "parameters": [
                                            {
                                                "name": "name",
                                                "values": [
                                                    "{\"de\":\"Passend dazu\",\"en\":\"Related Products\"}"
                                                ]
                                            },
                                            {
                                                "name": "type",
                                                "values": [
                                                    "accessories"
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
                                                                    "name": "layout",
                                                                    "values": [
                                                                        ""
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
                                        "visualElementModelUniqueKey": "cross-selling",
                                        "label": "Similar",
                                        "parameters": [
                                            {
                                                "name": "name",
                                                "values": [
                                                    "{\"de\":\"Ähnliche Artikel\",\"en\":\"Similar Products\"}"
                                                ]
                                            },
                                            {
                                                "name": "type",
                                                "values": [
                                                    "similar"
                                                ]
                                            },
                                            {
                                                "name": "accessor",
                                                "values": [
                                                    "similar"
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
                                                                        ""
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
                                    },
                                    {
                                        "visualElementModelUniqueKey": "cross-selling",
                                        "label": "Complementary (bought together)",
                                        "parameters": [
                                            {
                                                "name": "name",
                                                "values": [
                                                    "{\"de\":\"Kunden kauften auch\",\"en\":\"Bought together \"}"
                                                ]
                                            },
                                            {
                                                "name": "type",
                                                "values": [
                                                    "complementary"
                                                ]
                                            },
                                            {
                                                "name": "accessor",
                                                "values": [
                                                    "complementary"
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
                                                                        ""
                                                                    ]
                                                                },
                                                                {
                                                                    "name": "displayMode",
                                                                    "values": [
                                                                        "contain"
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
                                                                        "minimal"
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
                                        "visualElementModelUniqueKey": "cross-selling",
                                        "label": "Related",
                                        "parameters": [
                                            {
                                                "name": "name",
                                                "values": [
                                                    "{\"de\":\"Produkte\",\"en\":\"Related Items\"}"
                                                ]
                                            },
                                            {
                                                "name": "type",
                                                "values": [
                                                    "related"
                                                ]
                                            },
                                            {
                                                "name": "accessor",
                                                "values": [
                                                    "related"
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
                                                                        ""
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
                                                                    "name": "boxLayout",
                                                                    "values": [
                                                                        "minimal"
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

