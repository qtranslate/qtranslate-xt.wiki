This guide assumes that the reader is already familiar with the way of how [qTranslate-X](https://qtranslatexteam.wordpress.com/about/) works and with general purpose of this plugin, otherwise it is recommended to first read pages like [Startup Guide](https://qtranslatexteam.wordpress.com/startup-guide/), [FAQ](https://qtranslatexteam.wordpress.com/faq/), general [plugin description](https://wordpress.org/plugins/qtranslate-x/), and to have at least one site already successfully running under qTranslate-X.

Plugin [qTranslate-X](https://qtranslatexteam.wordpress.com/about/ "Plugin qTranslate-X") is designed to be configurable to support arbitrary themes and plugins. We are currently working to design and to improve the 3rd-party integration  framework and any [suggestion](https://qtranslatexteam.wordpress.com/contact-us/ "Contact Us") is very welcome. The integration framework took its alpha-shape in the [version 3.4](https://qtranslatexteam.wordpress.com/2015/05/15/release-notes-3-4/ "Release Notes for version 3.4"), and we plan to maintain the integration interface to be backward compatible from now on.

What is described below is implemented starting from version 3.4 or the latest version of qTranslate-X, available from [GitHub](https://github.com/qTranslate-Team/qtranslate-x "Plugin qTranslate-X at GitHub").

If you wish to add some translatable fields for custom plugins or themes, follow the steps below to create a [JSON](http://en.wikipedia.org/wiki/JSON "JSON file format")-encoded [configuration file](https://qtranslatexteam.wordpress.com/json-configuration-syntax/ "Syntax of JSON-encoded configuration file"). Once you got it working, do not forget to send your file to the plugin authors, to include it into their distribution. You may also ask the plugin authors to review these notes and to create an applicable configuration file. In many simple cases, all a developer would need to do is to set class “i18n-multilingual” on the fields that need to be multilingual.

### What does the integration mean?

1.  Any localization plugin needs to know which text fields are designed to be [multilingual](https://qtranslatexteam.wordpress.com/multilingual-fields/ "Multilingual Fields"). In case of qTranslate-X, it means to store multilingual text values for such fields and to provide an admin interface to edit multilingual values in a user-friendly way. Hence, the first task of integration is to provide the information about which fields are desired to be multilingual.
2.  The second task is to “translate” multilingual fields at frontend, which means that a text in currently active viewer language is extracted from each multilingual value to be displayed at frontend.

To _integrate_ a plugin or theme with qTranslate-X means to provide relevant information for these two tasks.

Below is the description of how integration can be done. There are a few [integrating plugins](https://qtranslatexteam.wordpress.com/integrated/ "Integrated plugins") which already implement some of the methods described. It may be useful to look at their code, and to use them as a starting point for your own plugin if necessary.

### Configuration is loaded from a collection of JSON-encoded files.

Configuration page `"/wp-admin/options-general.php?page=qtranslate-x#integration"` provides options “Configuration Files” and “Custom Configuration”, which load configuration for qTranslate-X from file [i18n-config.json](https://github.com/qTranslate-Team/qtranslate-x/blob/master/i18n-config.json "Default configuration file for qTranslate-X") distributed with the plugin, and/or from 3rd-party files in [JSON-encoded format](https://qtranslatexteam.wordpress.com/json-configuration-syntax/ "Syntax of JSON-encoded configuration"). Other plugins and themes may include file `i18n-config.json` in the root folder of their distribution for qTranslate-X to pick it up and to load on a plugin activation or on a theme switch.

The following places are searched for `i18n-config.json` files on a plugin activation or on a switch of the theme (in the order of priority):

*   `/wp-content/themes/[active theme]/i18n-config.json`
*   `/wp-content/mu-plugins/[any active plugin]/i18n-config.json`
*   `/wp-content/plugins/[any active plugin]/i18n-config.json`
*   `/wp-content/plugins/qtranslate-x/i18n-config/themes/[active theme slug]/i18n-config.json`
*   `/wp-content/plugins/qtranslate-x/i18n-config/plugins/[slug of any active plugin]/i18n-config.json`

These paths are listed for a standard WordPress installation. The actual paths may vary depending on your setup.

Option “Configuration Files” gets auto-adjusted if some relevant `i18n-config.json` files are found. A configuration files of deactivated plugins or theme get auto-removed from option “Configuration Files”. In most cases, this is what you would want to do, otherwise you may adjust option “Configuration Files” manually.

The configuration may be customized further through additional configuration files listed in option “Configuration Files”. Additional files are better to store outside of plugin/theme folder in order for them to survive the updates.

The order of files listed in option “Configuration Files” matters, since each next configuration file may override the values of some configuration tokens already provided within one of the previous files. Configuration provided in option “Custom Configuration” gets processed in the same way as the one loaded from files. It is a convenient shorthand for small enough pieces of configuration to try before they get finalized in some configuration file. “Custom Configuration” gets processed last, giving you an opportunity to override any other already loaded configuration token.

**Important**: After one of the configuration files is modified, the configuration needs to be re-saved by pressing button “Save Changes” on page `/wp-admin/options-general.php?page=qtranslate-x#integration`, in order for the file modifications to take effect.

In the majority of cases, a configuration file is the only thing that one needs in order to integrate a 3rd-party plugin or theme. A user may prepare such a file by oneself. Looking through the examples of [existent configuration files](https://github.com/qTranslate-Team/qtranslate-x/tree/master/i18n-config "Examples of configuration files") may help a lot.

If a more advanced PHP coding is needed to implement sophisticated additional filters and features, then creating a [separate integrating plugin](https://qtranslatexteam.wordpress.com/interface/ "Guide to writing an integrating plugin") is the only way. For example, in order to integrate plugin [WooCommerce](https://wordpress.org/plugins/woocommerce/) one needs to save the language in which an order was made in order to use the same language in communication e-mails with a customer later. This cannot be done in a general way through a simple configuration file, and therefore an integrating plugin has been created: [WooCommerce & qTranslate-X](https://wordpress.org/plugins/woocommerce-qtranslate-x).

### How to designate the fields to be multilingual?

There is a number of ways to declare multilingual fields:

1.  [JSON-encoded files](https://qtranslatexteam.wordpress.com/json-configuration-syntax/ "Syntax of JSON-encoded configuration") listed in option “Configuration Files” or JSON code provided in option “Custom Configuration” is the most flexible and general way.
2.  Attribute “class” of a field can be set to one of the following reserved names:
    *   `i18n-multilingual` — for multilingual input fields like `<input>` or `<textarea>` encoded with square-bracket `[:]` style.
    *   `i18n-multilingual-curly` — for multilingual input fields encoded with curly-bracket `{:}` style. Sometimes square bracket encoding interferes with and gets affected by WordPress shortcodes, which also use square brackets `[]` for their syntax. Then curly bracket encoding style may serve the need. It is equivalent to attribute `"encode":"{"` in JSON-encoded configuration.
    *   `i18n-multilingual-display` — a display element with no input, like `<div>`, `<span>`, `<option>`, etc. If it has a multilingual value, then it will respond to Language Switching Buttons. It is equivalent to attribute `"encode":"display"` in JSON-encoded configuration.
    *   `i18n-multilingual-term` — input field is processed as a term name, which is handled differently from normal input field by the underneath framework. It is equivalent to attribute `"encode":"term"` in JSON-encoded configuration.
    *   `i18n-multilingual-slug` — input field is processed as a slug name. An additional PHP coding is required to handle this kind of multilingual encoding. It is equivalent to attribute `"encode":"slug"` in JSON-encoded configuration.

    Providing these class names makes the same effect as listing the fields in [JSON-encoded files](https://qtranslatexteam.wordpress.com/json-configuration-syntax/ "Syntax of JSON-encoded configuration").

3.  The values of “id” and “class” attributes provided in options grouped under “Custom Fields” will be searched in HTML elements to make them multilingual on all admin pages accessed through `/wp-admin/post.php` page. These provide a lot of opportunities, but they do not cover all possible cases. What if we need to assign a field to be translatable on other than `/wp-admin/post.php` page? What if a field with the same “id” is translatable on one page and is regular field on another page? However, this method, implemented earlier, still works and is sometimes helpful for simple enough sites.
4.  A developer may choose to provide configuration programmatically through filters [‘i18n_admin_config’](https://github.com/qTranslate-Team/qtranslate-x/blob/master/admin/qtx_admin.php#L187 "Filter 'i18n_admin_config'") and [‘i18n_front_config’](https://github.com/qTranslate-Team/qtranslate-x/blob/master/qtranslate_frontend.php#L19 "Filter 'i18n_front_config'"), which allow to adjust ‘admin-config’ and ‘front-config’ branches of the configuration respectively. Look up their documentation in the [source code](https://github.com/qTranslate-Team/qtranslate-x).
5.  As a last resort, one may enter raw [multilingual value](https://qtranslatexteam.wordpress.com/multilingual-fields/ "Multilingual raw value syntax") in any text field manually. The frontend may show it translated if an applicable filter happened to be on the way.

### How to translate multilingual fields at frontend?

Once multilingual field is declared and a multilingual value is stored in the field using one of the methods described above, the frontend may still show the raw multilingual value as is without translation. There are a few ways to make multilingual field to be displayed translated.

1.  Use WordPress translation function `__()`. A multilingual text gets translated whenever it is passed through the standard WordPress [translation](https://codex.wordpress.org/Function_Reference/translate) function `__()`.
2.  Use WordPress filters. Many themes and plugins pass a value through  a call to “`apply_filters('filter_name',$text);`“. Once you find out which filter is in effect, you may list its name in configuration option “Custom Filters”, or in token ‘filters’ of ‘front-config’ branch of [JSON-encoded configuration](https://qtranslatexteam.wordpress.com/json-configuration-syntax/#filters "Syntax of JSON-encoded configuration").
3.  A developer may use one of the [designated interface](https://qtranslatexteam.wordpress.com/interface/ "Designated interface functions and filters") filters to pass a value through in order to get it translated. This method is applicable to both front- and admin-end.

A number of commonly used filters are always enabled by default. For example, filter ‘the_content’ is applied on the whole content of a page or post. If there is some multilingual text in the content, it will get translated then. There are many more filters enabled by default, which you may look up in the code or in [i18n-config.json](https://github.com/qTranslate-Team/qtranslate-x/blob/master/i18n-config.json) default configuration. Those filters make the majority of themes and plugins to work without an additional coding or configuration, but there are a lot of special cases as well.

### Need additional javascript functionality?

It is easy enough to inject your own additional integrating java script with configuration tokens ‘js-conf’ and ‘js-exec’.  
Read [Guide for Custom Java Scripts](https://qtranslatexteam.wordpress.com/java-scripts/) for more information.

### When JSON-encoded configuration is not enough.

If JSON-encode configuration cannot satisfy all your needs, then an additional integrating plugin or a child theme may be developed to facilitate whatever extra complex functionality is needed. Read [PHP Developer Guide](https://qtranslatexteam.wordpress.com/interface/ "Writing an integrating plugin") for more information.

### Help wanted!

The integration framework is still being developed and a few crucial design decisions are still to be made. Please, use [contact form](https://qtranslatexteam.wordpress.com/contact-us/ "Contact Us") or comments below to communicate to us any ideas you may have.
