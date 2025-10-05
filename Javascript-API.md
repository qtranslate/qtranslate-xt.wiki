# New API since 3.16.0  
Designed to be modular around the new `qTranx` entry point with a `qTranx.hooks` sub-module for multi-lingual hooks.  
New event handler based on WordPress action framework via `wp.hooks`. See [wordpress/hooks](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-hooks/).  
Yes that's two "_hooks_" interfaces but they serve different purposes, one for qTranslate multi-lingual content and the other is for integration of events in WordPress.

**Attention**! The legacy QTX API is supported with many functions **deprecated** in 3.16.0. They will be **removed** in 4.0.0.

See also [[Javascript-API-Migration-guide]]

## `qTranx` module

Technically it's bundled as ES module but it's simply a Javascript object when used externally.
Sources located in [js/core](https://github.com/qtranslate/qtranslate-xt/tree/master/js/core) and bundled with Webpack to provide these interfaces:

- `qTranx.config`
No one should use `qTranslateConfig` directly, it's produced from the PHP server and it's only meant for internal usage.  
The new `config` object is self-documented to provide a stable API independently of PHP. See [js/core/config/index.js](https://github.com/qtranslate/qtranslate-xt/blob/master/js/core/config/index.js).
Auto-generated doc might follow.

- `qTranx.hooks`
This module contains the functions to manipulate multi-lingual hooks such as content and display hooks.  
This replaces the QTX object to handle the multi-language hooks and LSB (Language Switching Buttons) but its API is unchanged here except deprecations.  
[TODO] Complete documentation for hooks. For now see [js/core/hooks/handler.js](https://github.com/qtranslate/qtranslate-xt/blob/master/js/core/hooks/handlers.js). Main functions:
  - addContentHook
  - addDisplayHook
  - getActiveLanguage

- `qTranx.ml`
New module for multi-language functions to parse ML tokens
  - splitLangs
  - splitTokens
  - parseTokens

## WP hooks
This replaces the `qtxLoadAdmin:<page>` events triggered with jQuery.

**New WP actions** triggered by `qTranx.hooks`:
- `qtranx.load`: when `qTranx.hooks` is ready to use for multi-language content
- `qtranx.languageSwitch (langTo, langFrom)`: after a language switch
- `qtranx.languageSwitchPre (langTo, langFrom)`: before a language switch

Subscribers should register their action callbacks to `wp.hooks`. See [wordpress/hooks](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-hooks/).  

Example: `wp.hooks.doAction('qtranx.load', 'my-org/my-plugin/my-function', my-callback-func)`.  
The second argument is just a string identifier so anonymous functions can also be removed.

*Note: the WP actions are string IDs intentionally lower-case as `qtranx.xxx` where `qtranx` is a pseudo-namespace for the WP hooks, unlike the `qTranx` ES module named with a JS camelCase convention. This also makes it easier to find the two different usages in the code.*

The new function `qTranx.isPageActive('pageId')` can be used if multiple pages are loaded in the same script.

### User example

A complete example with WP actions and `qTranx` API usage can be found in the internal ACF module [js/acf](https://github.com/qtranslate/qtranslate-xt/tree/master/js/acf)

## Deprecations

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


# Roadmap
- 3.16.0 - introduce new API with no breaking change
  - new `qTranx` module (entry point)
  - new event handler based on [wordpress/hooks](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-hooks/)
  - deprecate old JS qtx API
- 4.0.0: breaking changes
  - remove legacy JS qtx API and qtxLoadAdmin jQuery events
  - remove all deprecated functions and filters
