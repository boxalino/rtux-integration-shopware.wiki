**Please be aware that there have to be designed Layout Blocks in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Make sure there is a narrative linked to the widget "home" (this example)**

JSON samples of both elements are provided with these guidelines and must be imported in your Boxalino Intelligence Admin panel.
**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

## About
Similar to the _cross-selling_ integration, the CMS block slot content is being updated with the use of an observer.
A CMS element is similar to a _listing_ request/context: it can be used with facets as well.

The narrative CMS block is located in the *block category "Commerce"* , with the name *Boxalino Narrative*.
All properties are declared in the CMS block configuration from your Shopping Experience Layout.
The required properties are marked with a * (star).

## Steps
 ### 1.  Create the CMS request context service and declare it as a service
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml 

* the CMS request definition is available via [an interface](https://github.com/boxalino/rtux-shopware/blob/master/src/Service/Api/Request/Definition/ListingRequestDefinitionInterface.php) and has been declared as a service in [BoxalinoRealTimeUserExperienceApi](https://github.com/boxalino/rtux-api-php/blob/master/src/Resources/config/definition.xml#L22) repository

* the **default** CMS request context is done by extending the [context abstract provided in the Framework](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Request/CmsContextAbstract.php)
(check [integration CMS context definition class](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Framework/Request/Context/Cms.php))

### 2. Declare a service for the ApiCmsLoader

Shopware works with the concept of PageContentLoader, so there is one provided for the framework: 
https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCmsLoader.php

This content loader has to be declared as a service:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L18

The CMS definition request from step#1 must be declared via a setter injection with "setApiContext"
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L22

The ApiCmsLoader will return a _page_ per Shopware6 CMS elements standard.
In the BoxalinoRealTimeUserExperience plugin, the [ApiCmsModel](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiCmsLoader.php#L30) has been [declared as a preference for the requested API interface](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api.xml#L22)

### 3.Activate the CMS subscriber (part of BoxalinoRealTimeUserExperience plugin)

IIn the Framework has been created a [CMS subscriber](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCmsLoaderSubscriber.php).
The subscriber adds CMS content to the Shopware Experience pages  and can be extended in order to alter the provided logic/behavior.

In order to enable it, it has to be declared in your integration repository:
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/config/services/api/cms.xml#L27

> The context ApiCmsLoader is being used to read the configuration of the CMS block, make the request to Boxalino API and structure the response

> The subscriber ApiCmsLoaderSubscriber is being used to go through the layout`s sections & blocks and identify the narrative element, 
> https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Subscriber/ApiCmsLoaderSubscriber.php#L81
> A series of helper functions (createCmsSlotEntity, createCmsSlotCollection, createCmsBlockEntity) are provided.
> These functions can be used to further extend the layout with new sections (top, bottom) or new blocks in existing sections

### 4. Templating

The templates are configured in the JSON for the layout blocks _product_slider_ and _product_
https://github.com/boxalino/rtux-integration-shopware/blob/master/src/Resources/views/storefront/narrative/element/cms-element-product-slider.html.twig

There are minimum updates from the default Shopware6 templates.

### 5. Layout
The layout returned for the widget request is part of your [Boxalino Intelligence Narratives](https://intelligence.bx-cloud.com/#/app/narratives) configuration.

For this sample, a product slider will be returned.

## Layout Blocks JSON
> 
[
    {
        "id": 783,
        "uniqueKey": "product_slider",
        "parametersJsonScheme": "{\n  \"title\": \"Slider Parameters (per Shopware configurations)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"displayMode\": {\n      \"title\": \"Display Mode\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"standard\",\n        \"cover\",\n        \"contain\"\n      ]\n    },\n    \"verticalAlign\": {\n      \"title\": \"Vertical Align\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"flext-start\",\n        \"center\",\n        \"flex-end\"\n      ]\n    },\n    \"boxLayout\": {\n      \"title\": \"Layout Type\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"standard\",\n        \"image\",\n        \"minimal\"\n      ]\n    },\n    \"navigation\": {\n      \"title\": \"Navigation\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"rotate\": {\n      \"title\": \"Automatic sliding\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"border\": {\n      \"title\": \"Border\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"elMinWidth\": {\n      \"title\": \"Element Minimal Width\",\n      \"type\": \"string\",\n      \"description\": \"ex: 150px\"\n    },\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in English\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
        "format": null,
        "widgets": [],
        "parameters": [
            {
                "name": "template",
                "values": [
                    "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/element/cms-element-product-slider.html.twig"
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
    }
]


## Narratives Layout JSON
> [
    {
        "id": 728,
        "status": null,
        "uniqueKey": "home",
        "aliases": null,
        "widgets": [
            "home"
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
                                        "visualElementModelUniqueKey": "product_slider",
                                        "label": "Dynamic Product Slider",
                                        "parameters": [
                                            {
                                                "name": "title",
                                                "values": [
                                                    "{\"de\":\"Ihre persöhnliche Empfehlungen\",\"en\":\"Our recommendations for you\"}"
                                                ]
                                            },
                                            {
                                                "name": "accessor",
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
                                                "name": "verticalAlign",
                                                "values": [
                                                    ""
                                                ]
                                            },
                                            {
                                                "name": "navigation",
                                                "values": [
                                                    "true"
                                                ]
                                            },
                                            {
                                                "name": "rotate",
                                                "values": [
                                                    "true"
                                                ]
                                            },
                                            {
                                                "name": "border",
                                                "values": [
                                                    "true"
                                                ]
                                            },
                                            {
                                                "name": "elMinWidth",
                                                "values": [
                                                    "150px"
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
                                                    "visualElements": [
                                                        {
                                                            "visualElementModelUniqueKey": "product",
                                                            "label": "Dynamic product",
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
                                                                        ""
                                                                    ]
                                                                },
                                                                {
                                                                    "name": "displayMode",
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

