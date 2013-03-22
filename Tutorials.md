Managing scope with lang.hitch()
http://dojotoolkit.org/documentation/tutorials/1.8/hitch/


Creating new tools in toolmanager.js

Creating new widgets in tabmanager.js

### Styling using CSS

[Get Started with CSS](http://www.w3.org/Style/CSS/)

Most of the functional styling for the application is located in main.css.  This file sets the layout parameters, general behavior, and universal styling themes on all components in the page.  It overrides other css from .claro and .esri.  Additional styling is handled by the css “themes” which generally set the color and background gradients of elements that display colors relating to the set theme in the app config or what has been selected in AGO
There is an additional css file called ie.css that handles special CSS properties to ensure compliance with Microsoft’s Internet Explorer.  Several modules may contain their own css files that are specific to the contents of that widget’s layout and behavior and will only be downloaded if the widget is instantiated

***