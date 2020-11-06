JSON samples of all elements are provided with these guidelines and must be imported in your [Boxalino Intelligence Admin panel](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin).

**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

## Advanced >> Template Resources
The below samples will add the logic for the 3-strategies search:

`[
    {
        "id": 357,
        "uniqueKey": "some_results",
        "status": "active",
        "accessor": "hits-",
        "parameterValue": {
            "value": "_count",
            "operator": ">",
            "condtionalValue": "0",
            "parameters": null
        },
        "conditional": null,
        "simple": null,
        "ifResources": [],
        "elseResources": [],
        "afterResources": [],
        "elseText": null,
        "parameterValues": [],
        "parameters": []
    },
    {
        "id": 358,
        "uniqueKey": "sub_phrases",
        "status": "active",
        "accessor": "sub-phrases-",
        "parameterValue": {
            "value": "_count",
            "operator": ">",
            "condtionalValue": "0",
            "parameters": null
        },
        "conditional": null,
        "simple": null,
        "ifResources": [],
        "elseResources": [],
        "afterResources": [],
        "elseText": null,
        "parameterValues": [],
        "parameters": []
    }
]`

## Merchandising >> Facets
`[{"id":3141,"status":null,"widgets":["navigation","search"],"fieldNames":["products_brand"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Marke\",\"$$hashKey\":\"object:453\"},{\"language\":\"fr\",\"value\":\"Marque\",\"$$hashKey\":\"object:454\"}]"},{"name":"displaySelectedValues","value":""},{"name":"position","value":""},{"name":"showCounter","value":"true"},{"name":"icon","value":"null"},{"name":"visualisation","value":"multiselect"},{"name":"valueorderEnums","value":"counter"},{"name":"enumDisplaySize","value":"null"},{"name":"forceInclude","value":"true"},{"name":"order","value":"3"},{"name":"minDisplayCoverage","value":"null"},{"name":"enumDisplayMaxSize","value":"null"},{"name":"iconMap","value":"null"},{"name":"facet-value-correlation","value":"facetValueExtraInfo"},{"name":"fx-andSelectedValues","value":"false"},{"name":"fx-sortAscending","value":"true"}]},"dependencies":[],"route":"facets","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"flatWidgets":"navigation, search","flatFields":"brand","flatContexts":"","flatValues":["label: de=Marke,fr=Marque","order: 3"],"isSelected":true},{"id":3142,"status":null,"widgets":["navigation","search"],"fieldNames":["products_rating_average"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Bewertung\",\"$$hashKey\":\"object:531\"},{\"language\":\"fr\",\"value\":\"Note\",\"$$hashKey\":\"object:532\"}]"},{"name":"displaySelectedValues","value":""},{"name":"position","value":""},{"name":"showCounter","value":"true"},{"name":"icon","value":"null"},{"name":"visualisation","value":"stars"},{"name":"valueorderEnums","value":"counter"},{"name":"enumDisplaySize","value":"0"},{"name":"forceInclude","value":"true"},{"name":"order","value":"100"},{"name":"minDisplayCoverage","value":"null"},{"name":"enumDisplayMaxSize","value":"5"},{"name":"iconMap","value":"null"},{"name":"fx-range","value":"true"},{"name":"fx-numerical","value":"true"},{"name":"fx-boundsOnly","value":"true"}]},"dependencies":[],"route":"facets","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"flatWidgets":"navigation, search","flatFields":"rating_average","flatContexts":"","flatValues":["label: de=Bewertung,fr=Note","order: 100","enumDisplayMaxSize: 5"],"isSelected":true},{"id":3143,"status":null,"widgets":["navigation","search"],"fieldNames":["discountedPrice"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Preis\",\"$$hashKey\":\"object:531\"},{\"language\":\"fr\",\"value\":\"Prix\",\"$$hashKey\":\"object:532\"}]"},{"name":"displaySelectedValues","value":""},{"name":"position","value":""},{"name":"showCounter","value":""},{"name":"icon","value":"null"},{"name":"visualisation","value":"range"},{"name":"valueorderEnums","value":"counter"},{"name":"enumDisplaySize","value":"null"},{"name":"forceInclude","value":"true"},{"name":"order","value":"1"},{"name":"minDisplayCoverage","value":"null"},{"name":"enumDisplayMaxSize","value":"null"},{"name":"iconMap","value":"null"},{"name":"fx-range","value":"true"},{"name":"fx-numerical","value":"true"},{"name":"fx-boundsOnly","value":"true"},{"name":"rangeFromField","value":"min-price"},{"name":"rangeToField","value":"max-price"}]},"dependencies":[],"route":"facets","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"flatWidgets":"navigation, search","flatFields":"discountedPrice","flatContexts":"","flatValues":["label: de=Preis,fr=Prix","order: 1"],"isSelected":true}]`


## Marketing >> Layout Block
These are the layout blocks for a default setup:

`[
  {
    "id": 1031,
    "uniqueKey": "text_url_grid",
    "parametersJsonScheme": "{\n  \"title\": \"Text with Redirect\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"text\": {\n      \"type\": \"object\",\n      \"title\": \"Text\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Set text on German store\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Set text on French store\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Set text on English store\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Set text on Italian store\"\n        }\n      }\n    },\n    \"href\": {\n      \"type\": \"object\",\n      \"title\": \"Redirect\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Set redirect on German store\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Set redirect on French store\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Set redirect on English store\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Set redirect on Italian store\"\n        }\n      }\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "content-resource",
        "values": [
          "c-r=f"
        ]
      },
      {
        "name": "template",
        "values": [
          "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/api/text-with-redirect.html.twig"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 1032,
    "uniqueKey": "wrapper",
    "parametersJsonScheme": null,
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "template",
        "values": [
          "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/api/wrapper.html.twig"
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
    "contentResource": true,
    "isSelected": true
  },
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 775,
    "uniqueKey": "autocomplete_product_list",
    "parametersJsonScheme": "{\n  \"title\": \"Label\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"label in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"label in Italian\"\n        }\n      }\n    },\n    \"see_all_label\": {\n      \"type\": \"object\",\n      \"title\": \"See all link label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in Italian\"\n        }\n      }\n    },\n    \"see_all_link\": {\n      \"type\": \"object\",\n      \"title\": \"See all link\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in Italian\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 776,
    "uniqueKey": "product_list",
    "parametersJsonScheme": "{\n  \"title\": \"Product List\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"label in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"label in Italian\"\n        }\n      }\n    },\n    \"see_all_label\": {\n      \"type\": \"object\",\n      \"title\": \"See All Results Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"see all link label in Italian\"\n        }\n      }\n    },\n    \"see_all_link\": {\n      \"type\": \"object\",\n      \"title\": \"See All Results Link\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"see all link in Italian\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 778,
    "uniqueKey": "title",
    "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Title in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Title in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Title in Italian\"\n        }\n      }\n    }\n  }\n}",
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
    "contentResource": true,
    "isSelected": true
  },
  {
    "id": 782,
    "uniqueKey": "search_title",
    "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Normal Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Normal search title in Italian\"\n        }\n      }\n    },\n    \"corrected_title\": {\n      \"type\": \"object\",\n      \"title\": \"Corrected Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search title in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search title in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Corrected search title in Italian\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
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
    "contentResource": true,
    "isSelected": true
  },
  {
    "id": 783,
    "uniqueKey": "product_slider",
    "parametersJsonScheme": "{\n  \"title\": \"Slider Parameters (per Shopware configurations)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"displayMode\": {\n      \"title\": \"Display Mode\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"standard\",\n        \"cover\",\n        \"contain\"\n      ]\n    },\n    \"verticalAlign\": {\n      \"title\": \"Vertical Align\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"flext-start\",\n        \"center\",\n        \"flex-end\"\n      ]\n    },\n    \"boxLayout\": {\n      \"title\": \"Layout Type\",\n      \"type\": \"string\",\n      \"enum\": [\n        \"\",\n        \"standard\",\n        \"image\",\n        \"minimal\"\n      ]\n    },\n    \"navigation\": {\n      \"title\": \"Navigation\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"rotate\": {\n      \"title\": \"Automatic sliding\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"border\": {\n      \"title\": \"Border\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"elMinWidth\": {\n      \"title\": \"Element Minimal Width\",\n      \"type\": \"string\",\n      \"description\": \"ex: 150px\"\n    },\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in English\"\n        },\n        \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Slider Title in Italian\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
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
    "contentResource": true,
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
      },
      {
        "name": "template",
        "values": [
          "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/layout/header/suggest/suggestion-text.html.twig"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "contentResource": false,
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
    "contentResource": true,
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
    "contentResource": true,
    "isSelected": true
  },
  {
    "id": 787,
    "uniqueKey": "pagination",
    "parametersJsonScheme": {
      "title": "Pagination",
      "type": "object",
      "properties": {
        "accessor": {
          "type": "string",
          "description": "hits accessor (typically leave empty)"
        }
      }
    },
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 795,
    "uniqueKey": "sorting",
    "parametersJsonScheme": {
      "title": "Sorting",
      "type": "object",
      "properties": {
        "accessor": {
          "type": "string",
          "description": "hits accessor (typically leave empty)"
        }
      }
    },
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
    "contentResource": false,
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
                  ],
                  "value": ""
                }
              ],
              "visualElement": null,
              "subRenderings": [],
              "startVal": {
                "accessor": ""
              },
              "hiddenParams": {}
            },
            {
              "visualElementModelUniqueKey": "sorting",
              "label": null,
              "parameters": [
                {
                  "name": "accessor",
                  "values": [
                    ""
                  ],
                  "value": ""
                }
              ],
              "visualElement": null,
              "subRenderings": [],
              "startVal": {
                "accessor": ""
              },
              "hiddenParams": {}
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
    "contentResource": false,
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 806,
    "uniqueKey": "autocomplete_see_all",
    "parametersJsonScheme": "{\n  \"title\": \"Text with Link\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        },\n         \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"label in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"label in Italian\"\n        }\n      }\n    },\n    \"term\": {\n      \"type\": \"string\",\n      \"title\": \"Search Term\"\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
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
    "contentResource": false,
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 820,
    "uniqueKey": "cross-selling",
    "parametersJsonScheme": "{\n  \"title\": \"Cross-selling\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"name\": {\n      \"type\": \"object\",\n      \"title\": \"Name\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Name in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Name in English\"\n        },\n         \"fr\": {\n          \"type\": \"string\",\n          \"description\": \"Name in French\"\n        },\n        \"it\": {\n          \"type\": \"string\",\n          \"description\": \"Name in Italian\"\n        }\n      }\n    },\n    \"type\": {\n      \"type\": \"string\",\n      \"title\": \"Cross-selling Type\"\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty except for main type)\"\n    }\n  }\n}",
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
    "contentResource": false,
    "isSelected": true
  },
  {
    "id": 848,
    "uniqueKey": "facets",
    "parametersJsonScheme": {},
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
    "contentResource": false,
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
        "name": "position",
        "values": [
          "left"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=f"
        ]
      },
      {
        "name": "section",
        "values": [
          "sidebar"
        ]
      },
      {
        "name": "template",
        "values": [
          "@BoxalinoRealTimeUserExperienceIntegration/storefront/narrative/element/cms-element-sidebar-filter.html.twig"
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
              "subRenderings": [],
              "startVal": {},
              "hiddenParams": {}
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
    "contentResource": false,
    "isSelected": true
  }
]`


## Marketing >> Narratives
`[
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
    },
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
    },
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
    },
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
    },
    {
        "id": 783,
        "status": null,
        "uniqueKey": "search-default",
        "aliases": null,
        "widgets": [],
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
                                                    "label": "Facets -- do not get updated",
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
    },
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
