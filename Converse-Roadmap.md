# Short term

* Support for XEP-393 Message Styling [#1083](https://github.com/conversejs/converse.js/issues/1083)
* Add Web Push Notifications support [#1519](https://github.com/conversejs/converse.js/issues/1519)
* Change the directory/file structure of Converse
    * Create a plugins folder with subfolders for each plugins, which group relevant files together
    * Add README, index.js, test.js, config.js, components, templates etc. to each plugin folder
* [Use JSDoc to document configuration settings for `converse.initialize`](https://github.com/conversejs/converse.js/wiki/Use-JSDoc-to-document-configuration-settings-for-converse.initialize)

# Medium term

* Get rid of lodash templates, in favour of [lit-html](https://lit-html.polymer-project.org/)
* Never use the `_` lodash object, instead import individual methods, so that we can tree-shake
* [Decouple Skeletor Views from Models](https://github.com/conversejs/converse.js/wiki/Decouple-Skeletor-Views-from-Models)
* Replace Skeletor Views with LitElement components

# Longer term

* [Replace Models and Collections with Redux](https://github.com/conversejs/converse.js/wiki/Replace-Models-and-Collections-with-Redux)
