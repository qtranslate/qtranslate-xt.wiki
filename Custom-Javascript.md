## Integration
You can integrate your Javascript code with or without i18n config.

The `qTranx` API allows you to integrate your code with the Language Switching Buttons (LSB) and all multilingual fields hooked. When an LSB is pressed, the current content of the multilingual fields is stashed away into an internal storage, and the values for new language are fetched from internal storage and applied. You may supply a code to execute before and/or after the language switch is executed on each LSB click.

See more in [[Javascript API]] and [[Javascript Migration Guide]].

## Script loader

Two main approaches:
1. [i18n JSON configuration](JSON-Configuration): the key `js-exec` allows to execute the Javascript functionalities on admin pages. Scripts defined via `js-exec` run after the qTranslate-XT script.
2. WordPress API: custom scripts can also be enqueued without using `js-exec`. In that case, add a script dependency to the `qtranslate-admin-main` handle to make sure your script load after qTranslate core.

In any case **WordPress actions** are triggered from the core module on `document` when qTranslate core is loaded. Usually the main execution of your script will create hooks to such actions fired when LSB are ready to use or when the language is switched. To integrate your loader to such events see more in [Javascript API - WP hooks](https://github.com/qtranslate/qtranslate-xt/wiki/Javascript-API#wp-hooks). 

Note: though the custom scripts are executed after the main qTranslate script does not mean the `qTranx.hooks` is initialized yet. This happens before TinyMCE init or on page load, depending on the content of the page (type of editors) and the state of the Visual mode. Adding an event handler when the script is run should solve many issues of synchronization.

## i18n page configuration

JS code usually runs in pair with an integration setup defined in `admin-config.json`. The JS code can be synched for the execution on a specific page.

This allows to regroup several page handlers in the same script, avoiding a too small granularity and benefit from the browser cache. The page keys come from the `admin-config` entry in the i18n-config.json. Only the active keys for the page currently visited are passed, they could be several keys corresponding to different page selectors.

There must be some `pages` or `post_type` selector making the current page specific for the `qtranx.load` to be fired. Entries without specific selector are irrelevant since they would apply to all pages. If your script is defined for a single entry you don't need to worry about the page being selected as this is handled internally by qTranslate.

More detailed examples with a more advanced case of multiple pages handled by a single script:
### post
```
// i18n-config.json
"admin-config": {
    "post": {   // <--- page key
      "pages": {
        "post.php": "",
        "post-new.php": ""
      },
```
```
// JS handler for exec
if (qTranx.config.isPageActive('post'))
  wp.hooks.addAction('qtranx.load', '<my-namespace-post>' function() {
   // do exec for this entry...
});
```

### nav-menus
```
// i18n-config.json
"admin-config": {
    "nav-menus": { // <--- page key
      "pages": {
        "nav-menus.php": "action=edit|menu=\\d+|^$"
      },
```
```
// JS handler for exec
if (qTranx.config.isPageActive('nav-menus'))
  wp.hooks.addAction('qtranx.load', '<my-namespace-post>' function() {
   // do exec for this entry...
});
```