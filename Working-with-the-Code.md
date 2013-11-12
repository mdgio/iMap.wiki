### Managing scope 

There are several methods to force Javascript to operate as an object oriented language, including additonal libraries like CoffeScript and TypeScript.  Dojo uses serveral libraries to manage scope.  Use dojo/_base/lang (i.e "lang.hitch(this, <fxn>)") for callbacks and event handlers to make sure they run in the scope of your module. 
See the <a href="http://dojotoolkit.org/reference-guide/1.8/dojo/_base/lang.html#dojo-base-lang-hitch" target="_blank">Dojo Documentation</a>

### Configuring the Application

For configuring the application locally, see: 
* <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/configuration/app.js" target="_blank">app.js</a>
* <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/webmap.js" target="_blank">webmap.js</a>
* <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/AddLayers.js" target="_blank">AddLayers.js</a>

For registering and configuring your application as a template on ArcGIS Online visit the <a href="http://resources.arcgis.com/en/help/main/10.1/#/About_developing_with_ArcGIS_Online/01w100000089000000/" target="_blank">ESRI Help</a>
To match your applications config options and the available config options in ArcGIS Online use the file
<a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/configuration/config.js" target="_blank">config.js</a> and follow the <a href="http://resources.arcgis.com/en/help/main/10.1/#/Adding_configurable_parameters_to_templates/01w10000008n000000/" target="_blank">documentation</a>.

### Creating new Modules
Browse the code for help when working with Dojo, AMD, and the ArcGIS API.  Many issues might have already been encountered.

* When creating a new module, considering starting by copying/pasting an existing similar module.

* To add a new left pane tab, reference the comments in the <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/utilities/tabmanager.js" target="_blank">tabmanger.js</a> module 

* To add a new map tool, reference the comments in the <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/utilities/toolmanager.js" target="_blank">toolmanger.js</a> module 

* When creating a custom module for your application, the custom tabs for the Capital Budget fork can serve as a good reference.  See: <br>
&nbsp;&nbsp;&nbsp;<a href="https://github.com/juliafischer/iMap-CapitalBudget/tree/master/basicviewer/src/modules/custom" target="_blank">iMap Capital Budget Custom Modules</a> <br>
&nbsp;&nbsp;&nbsp;<a href="https://github.com/juliafischer/iMap-CapitalBudget/blob/master/basicviewer/src/modules/core/utilities/tabmanager.js" target="_blank">iMap Capital Budget tabmanager.js</a>

* Include environment.js in your module to gain access to browser/device settings.  It is a singleton, so can be called directly, without creating a new instance.  See: <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/utilities/environment.js" target="_blank">environment.js</a>

* Dojo/has is another good module for detecting capabilities of the browser: http://dojotoolkit.org/reference-guide/1.8/dojo/has.html

* The ArcGIS Map object (esri.map) can be referenced directly by any module by including the maphandler.js in your module.  It is a singleton, so can be called directly, without creating a new instance.  See: <a href="https://github.com/mdgio/iMap/blob/master/basicviewer/src/modules/core/utilities/maphandler.js" target="_blank">maphandler.js</a>

### Styling using CSS

[Get Started with CSS](http://www.w3.org/Style/CSS/)

Most of the functional styling for the application is located in main.css.  This file sets the layout parameters, general behavior, and universal styling themes on all components in the page.  It overrides other css from .claro and .esri.  Additional styling is handled by the css “themes” which generally set the color and background gradients of elements that display colors relating to the set theme in the app config or what has been selected in AGO
There is an additional css file called ie.css that handles special CSS properties to ensure compliance with Microsoft’s Internet Explorer.  Several modules may contain their own css files that are specific to the contents of that widget’s layout and behavior and will only be downloaded if the widget is instantiated


### Visual Aids

* <a href="http://staging.geodata.doit.maryland.gov/Documents/PDFs/Application Loading Workflow.pdf" target="_blank">Application Loading</a>
* <a href="http://staging.geodata.doit.maryland.gov/Documents/PDFs/MD iMap- 3- Application Workflow.pdf" target="_blank">Application Workflow</a>
* <a href="http://staging.geodata.doit.maryland.gov/Documents/PDFs/MD iMap- 10- Workflow.pdf" target="_blank" >Application Hosting</a>




***