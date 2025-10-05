### New API 3.16.0

The legacy QTX API is mostly supported with many functions deprecated in 3.16.0. They will be **removed** in 4.0.0.  
Using 3.16.0 in legacy mode *should be smooth* but here are the main steps to prepare for the next major release.

1. Main module  
The old `qTranslateX` objet becomes `qTranx.hooks`.  
You can simply replace `var qtx = qTranslateConfig.js.get_qtx()` by `var qtx = qTranx.hooks`.  
But you should better use `qTranx` explicitly to better see all the API calls also for `qTranx.config` and `qTranx.ml`. The `hooks` module is the biggest one but the API will surely be extended in the future.

2. jQuery Events -> WP actions  
For actions, replace
```
$(document).on('qtxLoadAdmin:post', function( event, qtx ) {
  /* run integration code (with qtx) */
});
```
with this for a single usage (*)
```
wp.hooks.addAction('qtranx.load', '<my-namespace>', function () {
    var qtx = qTranx.hooks;
    // you can keep such shortcut 
```

(*) You don't need to check the active page if your script is associated to a single page.
Only if the script is *shared* for multiple page i18n entries you may want to create the hook conditionally:
```
if (qTranx.config.isPageActive('post'))
   wp.hooks.addAction('qtranx.load', <my-namespace-post>, <my-loader-for-post>
if (qTranx.config.isPageActive('another-post-type'))
   wp.hooks.addAction('qtranx.load', <my-namespace-another-post-type>, <my-loader-for-another-post-type>
```
Example: [js/core/pages](https://github.com/qtranslate/qtranslate-xt/tree/master/js/core/pages)

3. Use new configuration  
Do NOT use `qTranslateConfig`. Replace it with properties usage like `qTranx.config.xxx`.
See also [#user-example](https://github.com/qtranslate/qtranslate-xt/wiki/Javascript-API#user-example)

4. Fix deprecations  
Check browser console and replace deprecated calls with the suggested ones. See below for a complete list.

## Deprecated in 3.16.0

**Attention**! Many functions are deprecated in 3.16.0. They will be **removed** in 4.0.0.

### Without message
DO NOT USE `qTranslateConfig` directly. It will be removed.
- Most of it is replaced by the new `qTranx.config` object, see above.
- For the active language use `qTranx.hooks.getActiveLanguage()` and `qTranx.hooks.switchActiveLanguage(lang)` if needed (the WP action provides the new language directly)

Deprecate the `qtxLoadAdmin:<page>` events triggered with jQuery. No warning can be displayed though. See [new actions](https://github.com/qtranslate/qtranslate-xt/wiki/_new#new-wp-actions-framework).

### With warnings
The legacy API (now from `qTranx.hooks` module) is bloated and confusing. 
- Deprecated by `addContentHook(s)/addDisplayHook(s)` that does the same job (e.g. with jQuery):
  - addContentHookC
  - addContentHookB
  - addContentHookId
  - addContentHookByIdC
  - addContentHookByIdB
  - addContentHookByIdName (2)
  - addContentHooksByTagInClass 
  - addContentHooksByClass (2)
  - addCustomContentHooks (1)
  - addDisplayHookById
  - addDisplayHooksByClass
  - addDisplayHooksByTagInClass
- Deprecated by `config` object
  - getLanguages
  - getFlagLocation
  - isLanguageEnabled
- Deprecate callbacks that should be internal
  - clickSwitchLanguage
  - copyContentFrom
  - toggleCopyFrom
  - onLoadLanguage
- Deprecate the LSB events, replaced by WP actions:
  - addLanguageSwitchListener
  - addLanguageSwitchBeforeListener
  - delLanguageSwitchBeforeListener
  - addLanguageSwitchAfterListener
  - delLanguageSwitchAfterListener

(1) Custom hooks will be removed from API, now handled internally without replacement. It was triggered for `post` page but this API creates complications. Custom fields are confusing as they are globals for IDs but not for class selectors, though they are documented to be triggered from `post` page only. In fact they should be part of the `post` page config, but they are not linked to a form.  
(2) Separator extracted from IDs or names should only be used for custom fields, but that functionality (poorly documented) is anyway broken as the names are HTML encoded... so no one should be using this...

## Roadmap
- 3.16.0 - introduce new API with no breaking change
  - new `qTranx` module (entry point)
  - new event handler based on [wordpress/hooks](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-hooks/)
  - deprecate old JS qtx API
- 4.0.0: breaking changes
  - remove legacy JS qtx API and qtxLoadAdmin jQuery events
  - remove all deprecated functions and filters
