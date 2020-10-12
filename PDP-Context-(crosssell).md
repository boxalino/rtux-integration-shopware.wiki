**Please be aware that there have to be designed Layout Blocks in Boxalino Intelligence Admin**
**and that there has to exist a narrative attached to the widget "<b>navigation</b>"**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

The default cross-selling integration is done by rewriting the cross-selling structures present in Shopware.
You can configure the service to set all your existing cross-selling rules as context parameters via the use of the [_setConfiguredProductsAsContextParameters_ method](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L17)

**No template requires adjustments for this integration**

## Steps
 ### 1. Declare a service for the cross-selling definition request 
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml 
(widget name, context, etc)

* the cross-selling request definition is available via an interface 
https://github.com/boxalino/rtux-shopware/blob/master/src/Service/Api/Request/Definition/ItemRequestDefinitionInterface.php
and has been declared as a service in BoxalinoRealTimeUserExperience

* the cross-selling request context is done by extending the context abstract provided in the Framework 
https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/ItemContextAbstract.php
(cross-selling context sample https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Framework/Request/Context/CrossSelling.php)

> as an integrator, you can either build your own (following the sample and interfaces requirements)  
> or extend it (it provides generic filters) for each use-case in order to set more filters if desired or other parameters (return fields, group by field, etc) 

<i>the CrossSelling[Context] will be the one to make the request by using an entity called RequestTransformer 
[https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/RequestTransformer.php] 
and adding extra filters per context: 
https://github.com/boxalino/rtux-shopware/blob/e284694d5e8356d9e0ab4c0ca4d58e135f67cd83/src/Framework/Request/ContextAbstract.php#L98
</i>

### 2. Set the ApiContextInterface created at step1 as a parameter for the ApiCrossSellingLoader class

Following the sample of CrossSellingPageLoader from Shopware6, a similar construct has been design to retrieve the data from the API.
https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCrossSellingLoader.php
this content loader requires the DI to the declared ApiContextInterface above: 
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L24 
and has been created&declared at the prior step https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L8

### 3. Add the pre-built subscriber

https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/crossselling.xml#L30


> The context ApiCrossSellingLoader is being used to make the request to Boxalino API, creates a collection of products
>and follows the Shopware6 strategy to create CrossSellingElements

*when the tracker will be available for installation, certain classes and data-segments will be added in order to track user movement 
and what content has been displayed.


### Layout

### Layout Blocks JSON
> [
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
]


### Narratives JSON
> [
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
]

