### From legacy QTX object to API 3.16.0

The legacy QTX API is mostly supported with many functions deprecated in 3.16.0. They will be **removed** in 4.0.0.  
The transition to 3.16.0 *should be smooth* but here are the main steps to prepare for the next major release.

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

4. Fix deprecations  
Check browser console and replace deprecated calls with the suggested ones. See also [Deprecated in 3.16.0](https://github.com/qtranslate/qtranslate-xt/wiki/Javascript-API#user-example).

### Examples
See also [#user-example](https://github.com/qtranslate/qtranslate-xt/wiki/Javascript-API#user-example)
