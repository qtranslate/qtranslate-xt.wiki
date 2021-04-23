`js-exec` and `js-conf` are deprecated. See below for conditional triggering.

~The [configuration](JSON-Configuration) keys ‘js-conf’ and ‘js-exec’ provide an opportunity to customize the java script on admin pages. Scripts defined via ‘js-conf’ run before the global object qTranslateX is constructed and provide opportunity to alter associative array qTranslateConfig, which is used to construct object qTranslateX. Oppositely, scripts defined by ‘js-exec’ tokens run when object qTranslateX already exists, providing opportunity to alter its functionality.~

Object qTranslateX holds and maintain all Language Switching Buttons (LSB) and all multilingual fields hooked. When an LSB is pressed, the current content of the multilingual fields is stashed away into an internal storage, and the values for new language are fetched from internal storage and applied. You may supply a code to execute before and/or after the language switch is executed on each LSB click.

Below is the list of provided java interface functions:

*   getLanguages() – returns an array keyed by two-letter language code. Example of usage:

    <pre>var langs = getLanguages();
    for(var lang_code in langs) {
    var lang_conf = langs[lang_code];
    // variables available:
    //lang_conf.name
    //lang_conf.flag
    //lang_conf.locale
    // and may be more properties later
    }
    </pre>

*   isLanguageEnabled(lang) – return true if two-letter code ‘lang’ defines an enabled language.
*   getFlagLocation() – returns URL to folder with flag images.
*   addLanguageSwitchBeforeListener(func) – the function passed will be called when user presses one of the Language Switching Buttons before the content of all fields hooked is replaced with an appropriate language. Two arguments are supplied:
    *   two-letter language code of currently active language from which the edit language is being switched.
    *   the language code to which the edit language is being switched.

    The value of “this” is set to the only global instance of qTranslateX object.

*   addLanguageSwitchAfterListener(func) – the function passed will be called when user presses one of the Language Switching Buttons after the content of all fields hooked is replaced with an appropriate language. Two arguments are supplied:
    *   two-letter language code of active language to which the edit language is already switched.
    *   the language code from which the edit language is being switched.

    The value of “this” is set to the only global instance of qTranslateX object.

*   enableLanguageSwitchingButtons(on)  – show/hide all the Language Switching Buttons on the page.

All functions are defined in `qTranslateConfig.qtx` object and can be called like:

<pre>qTranslateConfig.qtx.addLanguageSwitchBeforeListener(function(lang_from, lang_to){ your code here;});</pre>

Integrating plugin [WPBakery Visual Composer & qTranslate-X](https://wordpress.org/plugins/js-composer-qtranslate-x/) may be looked at as an example example of ‘js-exec’ usage.

## Conditional triggering

It could happen that code should only be executed for a given page defined in `admin-config.json` in relation to specific hooks (previously using `js-exec`, now deprecated).

Events named `'qtxLoadAdmin:[page-key]'` are triggered from the core module on `document` when the page is loaded. The main `qtx` object is passed as parameter.

Example of handler: `$(document).on('qtxLoadAdmin:post', function( event, qtx ) { /*...*/ } );`.

The page keys come from the `admin-config` entry in the i18n-config.json. Only the active keys for the page currently visited are passed, they could be several keys corresponding to different page selectors.

There must be some `pages` or `post_type` selector making the current page specific for the event to be fired. Entries without specific selector are irrelevant since they would apply to all pages.

More detailed examples:
### post
```
// i18n-config.json
"admin-config": {
    "post": {   // <--- page key
      "pages": {
        "post.php": "",
        "post-new.php": ""
      },
    // "js-exec" --> obsolete, remove this entry
```
```
// JS handler for exec (ES5)
$(document).on('qtxLoadAdmin:post', function(event, qtx) {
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
    // "js-exec" --> obsolete, remove this entry
```
```
// JS handler for exec (with ES6 arrow function)
$(document).on('qtxLoadAdmin:nav-menus', (event, qtx) => {
   // do exec for this entry...
});
```