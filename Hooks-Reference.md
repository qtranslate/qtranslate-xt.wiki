**Page under construction**

# PHP hooks

## Actions
- qtranslate_admin_load_config
- qtranslate_activation_hook
- qtranslate_add_admin_footer_js
- qtranslate_admin_notices_plugin_conflicts
- qtranslate_admin_options_update.php (typo!)
- qtranslate_add_row_migrate
- qtranslate_configuration
- qtranslate_deactivation_hook
- qtranslate_edit_config
- qtranslate_init_language ($url_info )
- qtranslate_language_column ($available_languages, $missing_languages )
- qtranslate_load_config
- qtranslate_load_front_admin ($url_info )
- qtranslate_save_config
- qtranslate_update_settings
- qtranslate_update_settings_admin
- qtranslate_update_settings_pre
- qtranslate_widget_init

## Filters
- qtranslate_admin_block_editor ($allow)
- qtranslate_admin_config ($admin_config)
- qtranslate_admin_sections ($custom_sections = array())
- qtranslate_available_languages_names ($available_languages_names)
- qtranslate_compatibility ($allow)
- qtranslate_convert_url ($url, $lang)
- qtranslate_front_config ($front_config)
- qtranslate_detect_admin_language ($url_info)
- qtranslate_detect_language ($url_info)
- qtranslate_language_detect_redirect ($url_lang, $url_orig, $url_info )
- qtranslate_option_config ($ops)
- qtranslate_option_config_admin ($options)
- qtranslate_parse_language_info_mode ($url_info, $url_mode)
- qtranslate_parse_language_info ($url_info, $link)
- qtranslate_url_del_language ($urlinfo, $url_mode)
- qtranslate_url_set_language ($urlinfo, $lang, $url_mode)
- qtranslate_widget_title ($title, $this)

## Deprecated Actions
- qtranslate_admin_css -> admin_enqueue_scripts
- qtranslate_admin_loadConfig -> qtranslate_admin_load_config
- qtranslate_editConfig -> qtranslate_edit_config
- qtranslate_languageColumn -> qtranslate_language_column
- qtranslate_loadConfig -> qtranslate_load_config
- qtranslate_saveConfig -> qtranslate_save_config

## Deprecated Filters
- i18n_admin_config -> qtranslate_admin_config
- i18n_content_translation_not_available -> qtranslate_content_translation_not_available
- i18n_front_config -> qtranslate_front_config
- qtranslate_admin_page_config -> None
- qtranslate_custom_fields -> None
- qtranslate_custom_field_classes -> None
- qtranslate_load_admin_page_config -> qtranslate_admin_config
- wp_translator -> None 

# Javascript hooks

WP actions
- qtranx.load: when qTranx.hooks is ready to use for multi-language content
- qtranx.languageSwitch (langTo, langFrom): after a language switch
- qtranx.languageSwitchPre (langTo, langFrom): before a language switch
