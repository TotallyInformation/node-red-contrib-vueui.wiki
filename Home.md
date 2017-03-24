Welcome to the node-red-contrib-vueui wiki!

Vue UI for Node-RED is aimed to be a simple to use web UI generator using [Vue.js](https://vuejs.org/) as the page framework.

This is designed to be complementary to Node-RED's own Dashboard UI which uses Angular and is a lot more complex but has the advantage of being very easy for beginners and non-coders to create a UI. vueui on the other hand, assumes some level of competence with HTML/CSS and also with JavaScript if you want to use the more dynamic features.

This WIKI will be used to document the design. There is also a [project for documenting requirements](https://github.com/TotallyInformation/node-red-contrib-vueui/projects/1).

[[User Stories]] - These document some anticipated uses of the tool to help define the requirements.

It is not intended to be a fully functional dashboard out of the box. It is intended to be a way to allow the user to create their own fully custom dashboard. At it's most simple it can be considered as a combination of several existing nodes - an http endpoint - a websocket - and a template editor. 

By default the page will be just about blank. All layout, styling and widgets will be supplied by the user, via the node configuration editor panel. 

[[ Potentially Useful ]] - some libraries or other projects to consider...

[[ Rendering ]] - Notes, issues and thoughts on how to get from a Vue template defined in Node-RED to a working, live, dynamically updateable page.