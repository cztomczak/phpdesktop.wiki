This are the settings for the "msie" section found in "settings.json"
file (see the [Settings](Settings) wiki page). These options are available only in the MSIE engine.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [error_page](#error_page)
- [smooth_scroll](#smooth_scroll)
- [enable_f5_refresh](#enable_f5_refresh)
- [show_context_menu](#show_context_menu)
- [disable_script_debugger](#disable_script_debugger)
- [hide_dialog_boxes](#hide_dialog_boxes)
- [silent_operations](#silent_operations)
- [use_themes](#use_themes)
- [autocomplete_forms](#autocomplete_forms)
- [windowed_select_control](#windowed_select_control)
- [disable_scrollbars](#disable_scrollbars)
- [flat_scrollbars](#flat_scrollbars)
- [utf8_url_encoding](#utf8_url_encoding)
- [dpi_aware](#dpi_aware)
- [registry_settings_path](#registry_settings_path)
- [registry_settings](#registry_settings)
- [features_per_process](#features_per_process)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### error_page
Default value: "error_page.html"

When navigation error happens (404, 500 or other) browser will
display contents of this static file, it must be an HTML file,
PHP file is not allowed. In that html file you can use two
template variables: `{{status_code}}` and `{{navigate_url}}`.

Possible status codes can be viewed here:
http://msdn.microsoft.com/en-us/library/aa768365(v=vs.85).aspx

If the status code was not provided by a web-server (could not
connect for example), then an HRESULT error code with negative
value will be provideed, see `INET_E_*` constants at the link above.

If an empty string is set, a default Internet Explorer error
message will be displayed.

### smooth_scroll
Default value: false

Whether smooth scrolling should be enabled.

### enable_f5_refresh
Default value: false

Enable F5 key to refresh the page.

### show_context_menu
Default value: false

Whether to show mouse context menu.

### disable_script_debugger
Default value: false

When this is false and there is a javascript error on a webpage, a dialog box appears asking whether to to launch a script debugger.

### hide_dialog_boxes
Default value: false

Whether to hide dialog boxes and messages. Critical errors and security
alerts are not suppressed.

### silent_operations
Default value: false

The browsing component will behave silently, no user interface
or user notification will occur.

When you set `disable_script_debugger`, `hide_dialog_boxes`
and `silent_operations`  to true, then you won't see any dialog
boxes when javascript error occurs, or any other unexpected
user interface controls or notifications. A recommended
way for  dealing with javascript errors is to use "window.onerror"
event, see [test_javascript_errors.php](../blob/master/phpdesktop-msie/www/test_javascript_errors.php) script.

### use_themes
Default value: true

Specifies whether hosted browser should use themes for pages
it displays.

### autocomplete_forms
Default value: false

Whether to enable AutoComplete in forms.

### windowed_select_control
Default value: true

Internet Explorer 7 or later.

Setting to true causes MSHTML to create standard Microsoft
Win32 "windowed" select and drop-down controls.

Setting to false causes MSHTML to use the Document Object Model
(DOM) to create native "windowless" select controls that can be
visually layered under other elements.

### disable_scrollbars
Default value: false

Disable scrollbars.

### flat_scrollbars
Default value: false

Use flat scrollbars.

### utf8_url_encoding
Default value: true

Whether to enable utf-8 encoding for urls.

### dpi_aware
Default value: false

Internet Explorer 8 or later. When set to true, causes layout
engine to calculate document pixels as 96 dots per inch (dpi).
Normally, a document pixel is the same size as a screen pixel.

### registry_settings_path
Default value: ""

Not yet implemented.

A path to registry (in HKEY_CURRENT_USER) where browser control
settings are stored. An example path would be:
"`Software\\My Application Name\\WebBrowser2 Settings`".

### registry_settings
Default value: {}

Not yet implemented.

The default settings can be found
in "HKEY_CURRENT_USER\Software\Microsoft\Internet Explorer\Main".

Example keys:

> "Anchor Underline" "yes" <br>
> "Cache_Update_Frequency" "Once_Per_Session" <br>
> "CompatibilityFlags" 0 <br>
> "Disable Script Debugger" "yes" <br>
> "Display Inline Images" "yes" <br>
> "Do404Search" 1 <br>
> "Enable Browser Extensions" "yes" <br>
> "FullScreen" "no" <br>
> "Local Page" "C:\Windows\system32\blank.htm" <br>
> "Play_Animations" "yes" <br>
> "Play_Background_Sounds" "yes" <br>
> "Use_DlgBox_Colors" "yes" <br>
> "UseClearType" "no" <br>
> "XMLHTTP" 1 <br>

> "Page_Transitions" <br>
> "CSS_Compat" <br>
> "Expand Alt Text" <br>
> "Display Inline Videos" <br>
> "Print_Background" <br>
> "Use Stylesheets" <br>
> "SmoothScroll" <br>
> "Show image placeholders" <br>
> "DisableScriptDebuggerIE" <br>
> "Move System Caret" <br>
> "Force Offscreen Composition" <br>
> "Enable AutoImageResize" <br>
> "UseThemes" <br>
> "UseHR" <br>
> "Disable_Local_Machine_Navigate" <br>
> "Cleanup HTCs" <br>
> "AlwaysAllowExecCommand" <br>

Browser features can be also controlled through "HKEY_CURRENT_USER\Software\Microsoft\Internet Explorer\Main\FeatureControl".

Example keys:

> FEATURE_RESTRICT_ABOUT_PROTOCOL_IE7 <br>
> FEATURE_AJAX_CONNECTIONEVENTS <br>
> FEATURE_SHOW_APP_PROTOCOL_WARN_DIALOG <br>
> FEATURE_BROWSER_EMULATION <br>
> FEATURE_ENABLE_CLIPCHILDREN_OPTIMIZATION <br>
> FEATURE_MANAGE_SCRIPT_CIRCULAR_REFS <br>
> FEATURE_ENABLE_SCRIPT_PASTE_URLACTION_IF_PROMPT <br>
> FEATURE_BLOCK_SETCAPTURE_XDOMAIN <br>
> FEATURE_CROSS_DOMAIN_REDIRECT_MITIGATION <br>
> FEATURE_DOWNLOAD_INITIATOR_HTTP_HEADER  <br>
> FEATURE_CFSTR_INETURLW_DRAGDROP_FORMAT  <br>
> FEATURE_BLOCK_CROSS_PROTOCOL_FILE_NAVIGATION  <br>
> FEATURE_IE6_DEFAULT_FRAME_NAVIGATION_BEHAVIOR  <br>
> FEATURE_VIEWLINKEDWEBOC_IS_UNSAFE  <br>
> FEATURE_GPU_RENDERING  <br>
> FEATURE_MAXCONNECTIONSPER1_0SERVER  <br>
> FEATURE_MAXCONNECTIONSPERSERVER  <br>
> FEATURE_IFRAME_MAILTO_THRESHOLD  <br>
> FEATURE_MIME_TREAT_IMAGE_AS_AUTHORITATIVE  <br>
> FEATURE_SECURITYBAND  <br>
> FEATURE_IVIEWOBJECTDRAW_DMLT9_WITH_GDI  <br>
> FEATURE_NINPUT_LEGACYMODE  <br>
> FEATURE_BLOCK_LMZ_IMG  <br>
> FEATURE_BLOCK_LMZ_OBJECT <br>
> FEATURE_BLOCK_LMZ_SCRIPT <br>
> FEATURE_ISOLATE_NAMED_WINDOWS <br>
> FEATURE_DOWNLOAD_PROMPT_META_CONTROL <br>
> FEATURE_SCRIPTURL_MITIGATION <br>
> FEATURE_WARN_ON_SEC_CERT_REV_FAILED <br>
> FEATURE_LOAD_SHDOCLC_RESOURCES <br>
> FEATURE_SPELLCHECKING <br>
> FEATURE_STATUS_BAR_THROTTLING <br>
> FEATURE_RESTRICT_CDL_CLSIDSNIFF <br>
> FEATURE_SHIM_MSHELP_COMBINE <br>
> FEATURE_WEBOC_DOCUMENT_ZOOM <br>
> FEATURE_WEBOC_MOVESIZECHILD <br>
> FEATURE_WEBSOCKET <br>
> FEATURE_WEBSOCKET_AUTHPROMPT <br>
> FEATURE_WEBSOCKET_CLOSETIMEOUT <br>
> FEATURE_WEBSOCKET_MAXCONNECTIONSPERSERVER <br>
> FEATURE_WEBSOCKET_FOLLOWHTTPREDIRECT <br>
> FEATURE_RESTRICTED_ZONE_WHEN_FILE_NOT_FOUND <br>

> For a description of these features see:<br>
> <a href='http://msdn.microsoft.com/en-us/library/ee330720(v=vs.85).aspx'>http://msdn.microsoft.com/en-us/library/ee330720(v=vs.85).aspx</a>

### features_per_process

Not yet implemented.

These browser control settings are set per application process.
It extends "registry_settings", but does not require creating
registry keys to set them. Available per process features:

> FEATURE_OBJECT_CACHING <br>
> FEATURE_ZONE_ELEVATION <br>
> FEATURE_MIME_HANDLING <br>
> FEATURE_MIME_SNIFFING <br>
> FEATURE_WINDOW_RESTRICTIONS <br>
> FEATURE_WEBOC_POPUPMANAGEMENT <br>
> FEATURE_BEHAVIORS <br>
> FEATURE_DISABLE_MK_PROTOCOL <br>
> FEATURE_SECURITYBAND <br>
> FEATURE_RESTRICT_ACTIVEXINSTALL <br>
> FEATURE_VALIDATE_NAVIGATE_URL <br>
> FEATURE_RESTRICT_FILEDOWNLOAD <br>
> FEATURE_ADDON_MANAGEMENT <br>
> FEATURE_HTTP_USERNAME_PASSWORD_DISABLE <br>
> FEATURE_SAFE_BINDTOOBJECT <br>
> FEATURE_UNC_SAVEDFILECHECK <br>
> FEATURE_GET_URL_DOM_FILEPATH_UNENCODED <br>
> FEATURE_TABBED_BROWSING <br>
> FEATURE_SSLUX <br>
> FEATURE_DISABLE_NAVIGATION_SOUNDS <br>
> FEATURE_DISABLE_LEGACY_COMPRESSION <br>
> FEATURE_FORCE_ADDR_AND_STATUS <br>
> FEATURE_XMLHTTP <br>
> FEATURE_DISABLE_TELNET_PROTOCOL <br>
> FEATURE_FEEDS <br>
> FEATURE_BLOCK_INPUT_PROMPTS <br>

These features should not be set through "registry_settings",
as they might be overwritten by per-process default values.

For a description of these features see: <a href='http://msdn.microsoft.com/en-us/library/ee330720(v=vs.85).aspx'>http://msdn.microsoft.com/en-us/library/ee330720(v=vs.85).aspx</a>
