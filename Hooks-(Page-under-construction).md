# PHP hooks

## Filters

```
// Customize the admin configuration for all pages.
// @param array $admin_config see 'admin-config' in i18n configuration.
qtranslate_admin_config ($admin_config)

// Customize the front configuration for all pages.
// @param array  $front_config see 'front-config' in i18n configuration.
qtranslate_front_config($front_config)

qtranslate_option_config_admin ($options)

qtranslate_admin_sections($custom_sections = array())

qtranslate_available_languages_names($available_languages_names)

// Allow qTranslate-XT to manage the block editor (single language mode)
// @param bool @allow
qtranslate_admin_block_editor($allow)

qtranslate_detect_language($url_info)

qtranslate_parse_language_info_mode($url_info, $url_mode)

// $url_info['language'] with the result
qtranslate_parse_language_info ($url_info, $link)

qtranslate_detect_admin_language ($url_info)

// @param string $url_lang proposed target URL for the active language to redirect to.
// @param string $url_orig original URL supplied to browser, which needs to be standardized.
// @param array $url_info a hash of various information parsed from original URL, cookies and other site configuration. The key names should be self-explanatory.
// @return mixed A new URL to be redirected to instead of $url_lang or "false" to cancel redirection.
qtranslate_language_detect_redirect ($url_lang, $url_orig, $url_info )

qtranslate_option_config ($ops)

qtranslate_compatibility ($allow)

qtranslate_convert_url ($url, $lang)

qtranslate_url_del_language ($urlinfo, $url_mode)

qtranslate_url_set_language ($urlinfo, $lang, $url_mode)

qtranslate_widget_title ($title, $this)

```

## Deprecated

```
i18n_admin_config -> qtranslate_admin_config
i18n_content_translation_not_available -> qtranslate_content_translation_not_available
i18n_front_config -> qtranslate_front_config
qtranslate_admin_page_config -> None
qtranslate_custom_fields -> None
qtranslate_custom_field_classes -> None
qtranslate_load_admin_page_config -> qtranslate_admin_config
wp_translator -> None 
```

# Javascript hooks

See new actions.