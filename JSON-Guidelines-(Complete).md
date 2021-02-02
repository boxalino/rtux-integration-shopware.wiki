JSON samples of all elements are provided with these guidelines and must be imported in your [Boxalino Intelligence Admin panel](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin).

**Make sure to replace the _@BoxalinoRealTimeUserExperienceIntegration_ namespace with your project`s**

## Advanced >> Template Resources
The below samples will add the logic for the 3-strategies search:

`[{"id":357,"uniqueKey":"some_results","status":"active","accessor":"hits-","parameterValue":{"value":"_count","operator":">","condtionalValue":"0","parameters":null},"conditional":null,"simple":null,"ifResources":[],"elseResources":[],"afterResources":[],"elseText":null,"parameterValues":[],"parameters":[],"route":"template-resources","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":358,"uniqueKey":"sub_phrases","status":"active","accessor":"sub-phrases-","parameterValue":{"value":"_count","operator":">","condtionalValue":"0","parameters":null},"conditional":null,"simple":null,"ifResources":[],"elseResources":[],"afterResources":[],"elseText":null,"parameterValues":[],"parameters":[],"route":"template-resources","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":411,"uniqueKey":"brand-name","status":"active","accessor":"context-parameter-","parameterValue":{"value":"brand","operator":null,"condtionalValue":null,"parameters":null},"conditional":null,"simple":null,"ifResources":[],"elseResources":[],"afterResources":[],"elseText":null,"parameterValues":[],"parameters":[],"route":"template-resources","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":412,"uniqueKey":"brand-list","status":"active","accessor":"facet-options-","parameterValue":{"value":"iterate-facet-options-products_brand","operator":null,"condtionalValue":null,"parameters":null},"conditional":null,"simple":null,"ifResources":[],"elseResources":[],"afterResources":[],"elseText":null,"parameterValues":[],"parameters":[],"route":"template-resources","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true}]`

## Merchandising >> Facets
It will load the following facets: products_brand, price, rating and free shipping.

`[{"id":3237,"status":null,"widgets":["autocompletion","navigation","search"],"fieldNames":["products_brand"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null,"$$hashKey":"object:995"}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Hersteller\",\"$$hashKey\":\"object:453\"},{\"language\":\"en\",\"value\":\"Manufacturers\",\"$$hashKey\":\"object:454\"}, {\"language\":\"fr\",\"value\":\"Marques\",\"$$hashKey\":\"object:455\"},{\"language\":\"it\",\"value\":\"Marche\",\"$$hashKey\":\"object:456\"}]"},{"name":"displaySelectedValues","value":""},{"name":"position","value":""},{"name":"showCounter","value":"true"},{"name":"icon","value":"null"},{"name":"visualisation","value":"multiselect"},{"name":"valueorderEnums","value":"counter"},{"name":"enumDisplaySize","value":"null"},{"name":"forceInclude","value":"true"},{"name":"order","value":"1"},{"name":"minDisplayCoverage","value":"null"},{"name":"enumDisplayMaxSize","value":"null"},{"name":"iconMap","value":"null"},{"name":"facet-value-correlation","value":"facetValueExtraInfo"},{"name":"fx-andSelectedValues","value":"false"},{"name":"fx-sortAscending","value":"true"}],"label":[{"language":"de","value":"Hersteller","$$hashKey":"object:453"},{"language":"en","value":"Manufacturers","$$hashKey":"object:454"},{"language":"fr","value":"Marques","$$hashKey":"object:455"},{"language":"it","value":"Marche","$$hashKey":"object:456"}],"displaySelectedValues":"","position":"","showCounter":"true","icon":"null","visualisation":"multiselect","valueorderEnums":"counter","enumDisplaySize":null,"forceInclude":"true","order":1,"minDisplayCoverage":null,"enumDisplayMaxSize":null,"iconMap":null,"facet-value-correlation":"facetValueExtraInfo","fx-andSelectedValues":"false","fx-sortAscending":"true"},"dependencies":[],"flatWidgets":"autocompletion, navigation, search","flatFields":"brand","flatContexts":"","flatValues":["label: de=Hersteller,en=Manufacturers,fr=Marques,it=Marche","order: 1"]},{"id":3238,"status":null,"widgets":["brand","navigation","search"],"fieldNames":["products_rating_average"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null,"$$hashKey":"object:1002"}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Bewertung\",\"$$hashKey\":\"object:531\"},{\"language\":\"en\",\"value\":\"Rating\",\"$$hashKey\":\"object:532\"},{\"language\":\"fr\",\"value\":\"Évaluation\",\"$$hashKey\":\"object:533\"},{\"language\":\"it\",\"value\":\"Valutazione\",\"$$hashKey\":\"object:534\"}]","$$hashKey":"object:1495"},{"name":"displaySelectedValues","value":"","$$hashKey":"object:1496"},{"name":"position","value":"","$$hashKey":"object:1497"},{"name":"showCounter","value":"true","$$hashKey":"object:1498"},{"name":"icon","value":"null","$$hashKey":"object:1499"},{"name":"visualisation","value":"stars","$$hashKey":"object:1500"},{"name":"valueorderEnums","value":"counter","$$hashKey":"object:1501"},{"name":"enumDisplaySize","value":"null","$$hashKey":"object:1502"},{"name":"forceInclude","value":"true","$$hashKey":"object:1503"},{"name":"order","value":5,"$$hashKey":"object:1504"},{"name":"minDisplayCoverage","value":"null","$$hashKey":"object:1505"},{"name":"enumDisplayMaxSize","value":"null","$$hashKey":"object:1506"},{"name":"iconMap","value":"null","$$hashKey":"object:1507"},{"name":"fx-range","value":"true","$$hashKey":"object:1508"},{"name":"fx-numerical","value":"true","$$hashKey":"object:1509"},{"name":"fx-boundsOnly","value":"true","$$hashKey":"object:1510"}],"label":[{"language":"de","value":"Bewertung","$$hashKey":"object:531"},{"language":"en","value":"Rating","$$hashKey":"object:532"},{"language":"fr","value":"Évaluation","$$hashKey":"object:533"},{"language":"it","value":"Valutazione","$$hashKey":"object:534"}],"displaySelectedValues":"","position":"","showCounter":"true","icon":"null","visualisation":"stars","valueorderEnums":"counter","enumDisplaySize":null,"forceInclude":"true","order":5,"minDisplayCoverage":null,"enumDisplayMaxSize":null,"iconMap":null,"fx-range":"true","fx-numerical":"true","fx-boundsOnly":"true"},"dependencies":[],"flatWidgets":"brand, navigation, search","flatFields":"rating_average","flatContexts":"","flatValues":["label: de=Bewertung,en=Rating,fr=Évaluation,it=Valutazione","order: 5"]},{"id":3239,"status":null,"widgets":["brand","navigation","search"],"fieldNames":["discountedPrice"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null,"$$hashKey":"object:1009"}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Preis\",\"$$hashKey\":\"object:531\"},{\"language\":\"en\",\"value\":\"Price\",\"$$hashKey\":\"object:532\"},{\"language\":\"fr\",\"value\":\"Prix\",\"$$hashKey\":\"object:533\"},{\"language\":\"it\",\"value\":\"Prezzo\",\"$$hashKey\":\"object:534\"}]","$$hashKey":"object:1579"},{"name":"displaySelectedValues","value":"","$$hashKey":"object:1580"},{"name":"position","value":"","$$hashKey":"object:1581"},{"name":"showCounter","value":"","$$hashKey":"object:1582"},{"name":"icon","value":"null","$$hashKey":"object:1583"},{"name":"visualisation","value":"range","$$hashKey":"object:1584"},{"name":"valueorderEnums","value":"counter","$$hashKey":"object:1585"},{"name":"enumDisplaySize","value":"null","$$hashKey":"object:1586"},{"name":"forceInclude","value":"true","$$hashKey":"object:1587"},{"name":"order","value":0,"$$hashKey":"object:1588"},{"name":"minDisplayCoverage","value":"null","$$hashKey":"object:1589"},{"name":"enumDisplayMaxSize","value":"null","$$hashKey":"object:1590"},{"name":"iconMap","value":"null","$$hashKey":"object:1591"},{"name":"fx-range","value":"true","$$hashKey":"object:1592"},{"name":"fx-numerical","value":"true","$$hashKey":"object:1593"},{"name":"fx-boundsOnly","value":"true","$$hashKey":"object:1594"},{"name":"rangeFromField","value":"min-price","$$hashKey":"object:1611"},{"name":"rangeToField","value":"max-price","$$hashKey":"object:1617"}],"label":[{"language":"de","value":"Preis","$$hashKey":"object:531"},{"language":"en","value":"Price","$$hashKey":"object:532"},{"language":"fr","value":"Prix","$$hashKey":"object:533"},{"language":"it","value":"Prezzo","$$hashKey":"object:534"}],"displaySelectedValues":"","position":"","showCounter":"","icon":"null","visualisation":"range","valueorderEnums":"counter","enumDisplaySize":null,"forceInclude":"true","order":0,"minDisplayCoverage":null,"enumDisplayMaxSize":null,"iconMap":null,"fx-range":"true","fx-numerical":"true","fx-boundsOnly":"true"},"dependencies":[],"flatWidgets":"brand, navigation, search","flatFields":"discountedPrice","flatContexts":"","flatValues":["label: de=Preis,en=Price,fr=Prix,it=Prezzo"]},{"id":3240,"status":null,"widgets":["brand","navigation","search"],"fieldNames":["products_shipping_free"],"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null,"$$hashKey":"object:1016"}],"request":{"fieldName":null,"numerical":null,"range":null,"maxCount":null,"minPopulation":null,"selectedValues":[],"andSelectedValues":null,"sortAscending":null,"boundsOnly":null,"evaluate":"","displayType":"","extraInfo":[{"name":"label","value":"[{\"language\":\"de\",\"value\":\"Versandkostenfrei\",\"$$hashKey\":\"object:453\"},{\"language\":\"en\",\"value\":\"Free Shipping\",\"$$hashKey\":\"object:454\"},{\"language\":\"fr\",\"value\":\"Livraison gratuite\",\"$$hashKey\":\"object:455\"},{\"language\":\"it\",\"value\":\"Spedizione gratuita\",\"$$hashKey\":\"object:456\"}]","$$hashKey":"object:1672"},{"name":"displaySelectedValues","value":"","$$hashKey":"object:1673"},{"name":"position","value":"","$$hashKey":"object:1674"},{"name":"showCounter","value":"true","$$hashKey":"object:1675"},{"name":"icon","value":"null","$$hashKey":"object:1676"},{"name":"visualisation","value":"switch","$$hashKey":"object:1677"},{"name":"valueorderEnums","value":"counter","$$hashKey":"object:1678"},{"name":"enumDisplaySize","value":"null","$$hashKey":"object:1679"},{"name":"forceInclude","value":"true","$$hashKey":"object:1680"},{"name":"order","value":3,"$$hashKey":"object:1681"},{"name":"minDisplayCoverage","value":"null","$$hashKey":"object:1682"},{"name":"enumDisplayMaxSize","value":"null","$$hashKey":"object:1683"},{"name":"iconMap","value":"null","$$hashKey":"object:1684"}],"label":[{"language":"de","value":"Versandkostenfrei","$$hashKey":"object:453"},{"language":"en","value":"Free Shipping","$$hashKey":"object:454"},{"language":"fr","value":"Livraison gratuite","$$hashKey":"object:455"},{"language":"it","value":"Spedizione gratuita","$$hashKey":"object:456"}],"displaySelectedValues":"","position":"","showCounter":"true","icon":"null","visualisation":"switch","valueorderEnums":"counter","enumDisplaySize":null,"forceInclude":"true","order":3,"minDisplayCoverage":null,"enumDisplayMaxSize":null,"iconMap":null},"dependencies":[],"flatWidgets":"brand, navigation, search","flatFields":"shipping_free","flatContexts":"","flatValues":["label: de=Versandkostenfrei,en=Free Shipping,fr=Livraison gratuite,it=Spedizione gratuita","order: 3"]}]`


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
`[{"id":1001,"status":null,"uniqueKey":"search-ajax-with-sidebar","aliases":null,"widgets":["search"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"fr","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-some_results}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[{"name":"position","values":["sidebar"]}],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"search_title","label":"Search/Corrected search title","parameters":[{"name":"title","values":["{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \",\"fr\":\"\",\"it\":\"\"}"]},{"name":"bx_alternate_title","values":["{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"]},{"name":"accessor","values":[""]},{"name":"corrected_title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"position","values":["top"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Product Listing Wrapper","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with sorting&pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product List","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"facets_sidebar","label":"Sidebar Facets","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"listing_wrapper","label":"Search listing section","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"search_title","label":"Search/Corrected search title","parameters":[{"name":"title","values":["{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \",\"fr\":\"\",\"it\":\"\"}"]},{"name":"bx_alternate_title","values":["{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"]},{"name":"accessor","values":[""]},{"name":"corrected_title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"facets","label":"Facets - get updated","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with sorting&pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product List","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}},{"parameters":null,"act":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-sub_phrases}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Subphrases title","parameters":[{"name":"title","values":["{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\",\"fr\":\"\",\"it\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Subphrases products sections","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Subphrase","parameters":[{"name":"title","values":["{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"sehe alle\",\"en\":\"see all\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":["sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Product box","parameters":[{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["cover"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"No results title","parameters":[{"name":"title","values":["{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\",\"fr\":\"\",\"it\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"No results products","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Products","parameters":[{"name":"title","values":["{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":["noresults[hitCount=4]"]},{"name":"hitCount","values":["8"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Simple product","parameters":[{"name":"layout","values":["standard"]},{"name":"displayMode","values":["standard"]},{"name":"accessor","values":[""]},{"name":"hitCount","values":["8"]},{"name":"boxLayout","values":["image"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}}],"indexesTrue":[0],"indexesFalse":[1]}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1041,"status":null,"uniqueKey":"home","aliases":null,"widgets":["home"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_slider","label":"Dynamic Product Slider","parameters":[{"name":"title","values":["{\"de\":\"Ihre persöhnliche Empfehlungen\",\"en\":\"Our recommendations for you\",\"fr\":\"Nos recommandations pour vous\",\"it\":\"I nostri consigli per te\"}"]},{"name":"accessor","values":[""]},{"name":"displayMode","values":["standard"]},{"name":"verticalAlign","values":[""]},{"name":"navigation","values":["true"]},{"name":"rotate","values":["true"]},{"name":"border","values":["true"]},{"name":"elMinWidth","values":["150px"]},{"name":"boxLayout","values":["standard"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Dynamic product","parameters":[{"name":"accessor","values":[""]},{"name":"layout","values":[""]},{"name":"displayMode","values":[""]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1042,"status":null,"uniqueKey":"cross-selling","aliases":null,"widgets":["accessories"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}],"metaTags":[],"h1":[{"language":"de","value":"Cross-selling on PDP"},{"language":"fr","value":"Cross-selling on PDP"},{"language":"it","value":""},{"language":"en","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"cross-selling","label":"Accessories","parameters":[{"name":"name","values":["{\"de\":\"Passend dazu\",\"en\":\"Related Products\"}"]},{"name":"type","values":["accessories"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":[""]},{"name":"displayMode","values":["standard"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":["standard"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"cross-selling","label":"Similar","parameters":[{"name":"name","values":["{\"de\":\"Ähnliche Artikel\",\"en\":\"Similar Products\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"type","values":["similar"]},{"name":"accessor","values":["similar"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":[""]},{"name":"displayMode","values":["cover"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":["image"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"cross-selling","label":"Complementary (bought together)","parameters":[{"name":"name","values":["{\"de\":\"Kunden kauften auch\",\"en\":\"Bought together \",\"fr\":\"\",\"it\":\"\"}"]},{"name":"type","values":["complementary"]},{"name":"accessor","values":["complementary"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":[""]},{"name":"displayMode","values":["contain"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":["minimal"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"cross-selling","label":"Related","parameters":[{"name":"name","values":["{\"de\":\"Produkte\",\"en\":\"Related Items\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"type","values":["related"]},{"name":"accessor","values":["related"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":[""]},{"name":"displayMode","values":["standard"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":["minimal"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1043,"status":null,"uniqueKey":"autocomplete","aliases":null,"widgets":["autocomplete"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""},{"language":"it","value":""},{"language":"en","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"autocomplete_wrapper","label":"Autocomplete","parameters":[{"name":"accessor","values":[""]},{"name":"callback","values":["getWrapperHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"autocomplete_text_list","label":"Suggestions List","parameters":[{"name":"accessor","values":[""]},{"name":"callback","values":["getSuggestionListHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"autocomplete_text","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"callback","values":["getSuggestionItemHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"autocomplete_product_list","label":"Product List","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]},{"name":"callback","values":["getProductListHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"autocomplete_product","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"callback","values":["getProducItemHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"autocomplete_see_all","label":"See all link","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"term","values":["$.requests[0].searchQuery^"]},{"name":"accessor","values":[""]},{"name":"callback","values":["getSeeAllHtml"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1044,"status":null,"uniqueKey":"navigation","aliases":null,"widgets":["navigation"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"en","value":""},{"language":"fr","value":""},{"language":"it","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"en","value":""},{"language":"fr","value":""},{"language":"it","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"en","value":""},{"language":"fr","value":""},{"language":"it","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[{"name":"position","values":["sidebar"]}],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"listing_wrapper","label":"Product Listing","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with pagination&sorting","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product Collection","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Dynamic Product","parameters":[{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"facets_sidebar","label":"Sidebar facets - ajax update","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"listing_wrapper","label":"Product Listing Wrapper","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"facets","label":"Facets - get updated","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with pagination&sorting","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product Collection","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Dynamic Product","parameters":[{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1045,"status":null,"uniqueKey":"brand","aliases":null,"widgets":["brand"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":"{{template-brand-name}}"},{"language":"en","value":"{{template-brand-name}}"},{"language":"fr","value":"{{template-brand-name}}"},{"language":"it","value":"{{template-brand-name}}"}],"metaTags":[{"name":"description","value":[{"language":"de","value":"{{template-brand-name}} description"},{"language":"en","value":"{{template-brand-name}} description"},{"language":"fr","value":"{{template-brand-name}} description"},{"language":"it","value":"{{template-brand-name}} description"}]},{"name":"author","value":[{"language":"de","value":"Boxalino AG"},{"language":"en","value":"Boxalino AG"},{"language":"fr","value":"Boxalino AG"},{"language":"it","value":"Boxalino AG"}]},{"name":"brand","value":[{"language":"de","value":"{{template-brand-name}}"},{"language":"en","value":"{{template-brand-name}}"},{"language":"fr","value":"{{template-brand-name}}"},{"language":"it","value":"{{template-brand-name}}"}]}],"h1":[{"language":"de","value":"{{template-brand-name}}"},{"language":"en","value":"{{template-brand-name}}"},{"language":"fr","value":"{{template-brand-name}}"},{"language":"it","value":"{{template-brand-name}}"}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":"[{\"label\":\"Marken\",\"link\":\"/brand/\"}]"},{"language":"en","value":"[{\"label\":\"Brands\",\"link\":\"/brand/\"}]"},{"language":"fr","value":"[{\"label\":\"Marken\",\"link\":\"/brand/\"}]"},{"language":"it","value":"[{\"label\":\"Brands\",\"link\":\"/brand/\"}]"}]},{"name":"keywords","value":[{"language":"de","value":"brand, dynamic, boxalino"},{"language":"en","value":"brand, dynamic, boxalino"},{"language":"fr","value":"brand, dynamic, boxalino"},{"language":"it","value":"brand, dynamic, boxalino"}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[{"name":"position","values":["sidebar"]}],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Title","parameters":[{"name":"title","values":["{\"de\":\"{{template-brand-name}} Produkte\",\"en\":\"{{template-brand-name}} Products\",\"fr\":\"{{template-brand-name}} Produits\",\"it\":\"{{template-brand-name}} Prodotti\"}"]},{"name":"position","values":["top"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Product Listing","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with pagination&sorting","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product Collection","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Dynamic Product","parameters":[{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"facets_sidebar","label":"Sidebar facets","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Brand title","parameters":[{"name":"title","values":["{\"de\":\"{{template-brand-name}}  Produkte\",\"en\":\"{{template-brand-name}}  Products\",\"fr\":\"{{template-brand-name}} Produits\",\"it\":\"{{template-brand-name}} Prodotti\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Product Listing Wrapper","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"facets","label":"Facets","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with pagination&sorting","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product Collection","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\",\"fr\":\"\",\"it\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Dynamic Product","parameters":[{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":1046,"status":null,"uniqueKey":"brand-list","aliases":null,"widgets":["navigation"],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":"Unsere Marken"},{"language":"en","value":"Our Brands"},{"language":"fr","value":"Our Brands"},{"language":"it","value":"Our Brands"}],"metaTags":[],"h1":[{"language":"de","value":"Unsere Marken"},{"language":"en","value":"Our Brands"},{"language":"fr","value":"Our Brands"},{"language":"it","value":"Our Brands"}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"en","value":""},{"language":"fr","value":""},{"language":"it","value":""}]}]},"contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[{"name":"navigationId","values":["362cd2bdb48745e5bc0bed6cda03a217"]}],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[],"orScriptConditions":null}],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Brands","parameters":[{"name":"title","values":["{\"de\":\"Unsere Marken\",\"en\":\"Our Brands\",\"fr\":\"Nos Marques\",\"it\":\"Nostri Marchi\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"wrapper","label":"Brand List","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"text_url_grid","label":"Brand name","parameters":[{"name":"text","values":["{\"de\":\"\",\"fr\":\"\",\"en\":\"{{#iterate-facet-options-products_brand}}{{iterate-facet-options-products_brand}}{{/iterate-facet-options-products_brand}}\",\"it\":\"\"}"]},{"name":"href","values":["{\"de\":\"\",\"fr\":\"\",\"en\":\"\",\"it\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":782,"status":null,"uniqueKey":"search-ajax","aliases":null,"widgets":[],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"fr","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-some_results}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"listing_wrapper","label":"Search listing section","parameters":[{"name":"section","values":[""]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"search_title","label":"Search/Corrected search title","parameters":[{"name":"title","values":["{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^' \"}"]},{"name":"bx_alternate_title","values":["{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"]},{"name":"accessor","values":[""]},{"name":"corrected_title","values":["{\"de\":\"\",\"en\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"facets","label":"Facets - get updated","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with sorting&pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Product List","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":["standard"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-sub_phrases}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Subphrases title","parameters":[{"name":"title","values":["{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Subphrases products sections","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Subphrase","parameters":[{"name":"title","values":["{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\"}"]},{"name":"see_all_label","values":["{\"de\":\"sehe alle\",\"en\":\"see all\"}"]},{"name":"see_all_link","values":["{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\"}"]},{"name":"accessor","values":["sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Product box","parameters":[{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["cover"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"No results title","parameters":[{"name":"title","values":["{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"No results products","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Products","parameters":[{"name":"title","values":["{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"accessor","values":["noresults"]},{"name":"hitCount","values":["8"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":"Simple product","parameters":[{"name":"layout","values":["standard"]},{"name":"displayMode","values":["standard"]},{"name":"accessor","values":[""]},{"name":"hitCount","values":["8"]},{"name":"boxLayout","values":["image"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}}],"indexesTrue":[0],"indexesFalse":[1]}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true},{"id":783,"status":null,"uniqueKey":"search-default","aliases":null,"widgets":[],"allWidgets":null,"parametersJsonScheme":null,"seoContent":{"title":[{"language":"de","value":""},{"language":"fr","value":""}],"metaTags":[],"h1":[{"language":"de","value":""},{"language":"fr","value":""}],"others":[{"name":"breadcrumbs","value":[{"language":"de","value":""},{"language":"fr","value":""}]}]},"contexts":[],"layoutModels":null,"acts":[{"parameters":[null],"chapter":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-some_results}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"search_title","label":"Search/Corrected search title","parameters":[{"name":"title","values":["{\"de\":\"Sucherbnisse fur  '$.requests[0].searchQuery^' \",\"en\":\"Results for '$.requests[0].searchQuery^'\"}"]},{"name":"bx_alternate_title","values":["{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"]},{"name":"accessor","values":[""]},{"name":"corrected_title","values":["{\"de\":\"\",\"en\":\"\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"facets","label":"Facets -- do not get updated","parameters":[],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Search listing section","parameters":[{"name":"section","values":[""]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"toolbar","label":"Toolbar with pagination&sorting","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"product_list","label":"Response product list","parameters":[{"name":"title","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"accessor","values":[""]},{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["standard"]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]},{"visualElementModelUniqueKey":"pagination","label":"Pagination","parameters":[{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActBranching","contexts":[{"choiceIds":[],"journeySteps":[],"variantIds":[],"excludedUseCaseIds":[],"languages":[],"queryTexts":[],"emptyQuery":null,"fromIndex":null,"toIndex":null,"contextItems":[],"contextParameters":[],"orContextParameters":null,"checkOtherContextParametersNotSetExclusive":null,"checkOtherContextParametersNotSetList":[],"filters":[],"orFilters":null,"checkOtherFiltersNotSetExclusive":null,"checkOtherFiltersNotSetList":[],"segmentationUniqueKeys":[],"scriptConditions":[{"expression":"{{template-sub_phrases}}","operator":"","values":[],"orCondition":false}],"orScriptConditions":false}],"subActs":[{"parameters":[null],"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"Subphrases title","parameters":[{"name":"title","values":["{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"Subphrases products sections","parameters":[{"name":"section","values":[""]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Subphrase","parameters":[{"name":"title","values":["{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\"}"]},{"name":"see_all_label","values":["{\"de\":\"sehe alle\",\"en\":\"see all\"}"]},{"name":"see_all_link","values":["{\"de\":\"?search={{sub-phrases-queryText}}\",\"en\":\"?search={{sub-phrases-queryText}}\"}"]},{"name":"accessor","values":["sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":["minimal"]},{"name":"displayMode","values":["cover"]},{"name":"accessor","values":[""]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}},{"parameters":null,"act":{"format":"CPOActChapter","contexts":[],"subActs":[],"journeyStepUniqueKeys":null,"callToActions":null,"renderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"title","label":"No results title","parameters":[{"name":"title","values":["{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\"}"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]},{"visualElementModelUniqueKey":"listing_wrapper","label":"No results products","parameters":[{"name":"section","values":[""]},{"name":"accessor","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product_list","label":"Products","parameters":[{"name":"title","values":["{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might also like\"}"]},{"name":"see_all_label","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"see_all_link","values":["{\"de\":\"\",\"en\":\"\"}"]},{"name":"accessor","values":["noresults"]},{"name":"hitCount","values":["8"]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[{"visualElementModelUniqueKey":"product","label":null,"parameters":[{"name":"layout","values":["standard"]},{"name":"displayMode","values":["standard"]},{"name":"accessor","values":[""]},{"name":"hitCount","values":["8"]},{"name":"boxLayout","values":[""]}],"visualElement":null,"subRenderings":[{"parameters":[null],"rendering":{"contexts":[],"layoutModels":[],"visualElements":[],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}]}],"parameters":null}}],"parameters":null}}],"indexesTrue":[0],"indexesFalse":[1]}}],"indexesTrue":[0],"indexesFalse":[1]}}],"parameters":[],"route":"narratives","reqParams":null,"$fromServer":true,"parentResource":null,"restangularCollection":false,"isSelected":true}]`


## Strategies >> Touch Point Optimizers >> Search block >> _search_ WPO
Due to the nature of the autocomplete client-side integration, the return fields (used in the JS for rendering the content) must be configured as a rule in the **search WPO** from Intelligence Admin.

`[ { "id": 0, "useCaseModelSource": "library", "useCaseModelId": 144, "useCaseModelVersion": 1, "useCaseModelSubVersion": 1, "name": "Add Return Fields (simple)", "order": "0", "orGroup": null, "fromIndex": -1, "toIndex": -1, "maxWeight": null, "variant": "", "scope": "local", "overwriteLevel": 1, "overwriteLabel": [ null ], "globalTargetTags": [ null ], "active": true, "parameters": [ { "name": "fields", "value": { "format": "StringParameterValues", "values": "title,discountedPrice,products_seo_url,products_image,products_group_id" }, "scope": "global" } ], "segmentationIds": null, "segmentationUniqueKeys": [], "CPOInitiativeId": null, "notes": null, "options": { "status": null, "includeWidgets": null, "excludeWidgets": null, "allWidgets": null, "conditionalSegments": null, "conditionalProductSelections": null, "ordering": null, "parameters": [ { "name": "system", "values": [ "false" ] } ], "allLinkedAccounts": null, "accounts": null }, "icons": { "strategy": { "value": "cpo_sales.png", "tooltip": "SALES OPTIMIZATION" }, "level": { "value": "L1", "tooltip": "LEVEL 1 - ONLINE CONVERSIONS" }, "initiative": { "value": "fa-folder", "tooltip": "RELEVANT SOFT-CRITERIA" }, "character": { "value": "fa-sort-amount-asc", "tooltip": "RANKER: Promote products based on a numeric attribute value (e.g: boost the products based on sales count)" }, "mode": { "label": "UP", "value": "up-color", "tooltip": "USE-CASE PARAMETRIZATION: Defined values and attributes of Use Cases configuring the desired business rules" } }, "sections": [ { "id": "main", "label": "Values", "active": true } ], "status": true, "isSelected": true } ]`