## The content of this wiki page matches the integration scenario - All-At-Once
**It is described in the [Building Up the Integration Layer All-At-Once chapter](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6#Building-up-the-Integration-Layer---All-At-Once)**

### Upon request, the Boxalino team can _assist_ a full-feature deploy for the integration process kick-off.

When your own integration repository has been created, please share the **namespace** in order to load the Layout Blocks and set the default narrative layouts in the account. Reach out on Slack whenever you`re ready.

**The full integration repository must be replicated ONLY if a full-feature test is desired. Otherwise, create a simple Shopware6 repository and follow the integration per your project features requirement.**

## Prerequisites
Per [integration setup](https://github.com/boxalino/rtux-integration-shopware#setup) steps, from a project level, please run:
   * `composer require boxalino/rtux-shopware` (use latest available tag)
   * `composer require boxalino/data-integration-shopware6` (use latest available tag)
   * `./bin/console plugin:refresh`
   * `./bin/console plugin:install --activate --clearCache BoxalinoDataIntegration BoxalinoRealTimeUserExperience`

**If there is no requirement of a full-feature integration, please use the [tag 1.0.0](https://github.com/boxalino/rtux-integration-shopware/tree/1.0.0) as a source for the integration layer base.**

## Setup
1. Copy (not clone!) the integration repository [src](https://github.com/boxalino/rtux-integration-shopware/tree/master/src) in **your own private repository/project codebase**

2. Change the namespace by:
    * update your project`s the composer.json dependencies, psr-4 & extra declaration as seen on [composer.json](https://github.com/boxalino/rtux-integration-shopware/blob/master/composer.json)
    * update/replace the [shopware-plugin-class](https://github.com/boxalino/rtux-integration-shopware/blob/master/src/BoxalinoRealTimeUserExperienceIntegration.php) based on what is defined in your integration shopware-repository composer.json
    * replacing the **Boxalino\RealTimeUserExperienceIntegration** with your own project namespace

3. **Communicate your project namespace** back to Boxalino. We will load the [_elements JSON_](https://github.com/boxalino/rtux-integration-shopware/wiki/JSON-Guidelines-(Complete)) and load the default narrative layouts in your account (step 8 in the Integration Setup)

4. Activate the plugins (Shopware 6 way)
    * your plugin activation

5. Re-compile the theme (administration and frontend)
    * `./bin/build-administration.sh`
    * `./bin/build-storefront.sh`

6. Set plugin configurations (for framework and exporter)
    * set the exporter configuration per Sales Channel and disable the plugin where it is not in use. 
    * the Headless channel must have the plugin disabled

7. Run the exporter to create the data index 
    * `./bin/console boxalino:di:full:product`
    * each repository has it`s own individual logger handler; the logs are saved in boxalino-di-*.log files

8. Per Shopware6 layout-strategy, the category uses the Shopping Experiences layouts. _In order to enable navigation and edit the home page - new layouts with the narrative CMS block needs to be created._ 
    * Review our recommendations for CMS https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/354877485/CMS+Element+for+Shopping+Experiences
    * The block is found in the block category "Commerce" , with the name Boxalino Narrative. 
    * All properties are declared in the CMS block configuration from your Shopping Experience Layout. Once the plugins have been enabled and we have access to your setup, I can do a base configuration for the generic layouts.
    * For "_navigation_" - create 2 new different **Landing Pages** layouts - with sidebar and without.


**Please be aware that the API request will not be possible until there is an active data index for the account (step #7).**

**Please be aware that the Narrative layout, Facets and Layout Blocks are found in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin)**

**Please be aware that [the Layout Blocks, Facets & Narratives](https://github.com/boxalino/rtux-integration-shopware/wiki/JSON-Guidelines-(Complete)) must be configured in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin) in order for the API requests to return any content.**

## Integration Review
Once the code-base is complete with the Data Exporter Layer, Data Framework Layer and the Integration Layer, **the integration team must review & adapt every feature integration** as presented here https://github.com/boxalino/rtux-integration-shopware/wiki/Features-Integration