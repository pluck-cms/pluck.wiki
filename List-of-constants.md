**If you are working on code for pluck (whether this is code for a module, for a theme or you are working on the main code), there are some built in constants you can use. This page lists them in an easy table.**

The **area** listed in the table below, refers to the area in which you can use the variable. We have two areas:
  * _site_ - you can use the constant on the main site only
  * _all_ - you can use the constant in both the admin center and on the main site

Constant | Default value | Introduced in version | Area
---------|---------------|-----------------------|-----
<html><pre>PLUCK_VERSION</pre></html> | The version of pluck. | 4.7 | all
<html><pre>SITE_URL</pre></html> | The complete URL of your pluck installation. | 4.7 | all
<html><pre>SITE_TITLE</pre></html> | The site title. | 4.7 | all
<html><pre>EMAIL</pre></html> | E-mail address set by the user. | 4.7 | all
<html><pre>LANG</pre></html> | Language set by the user (for example 'en') | 4.7 | all
<html><pre>LANG_FILE</pre></html> | Language set by the user (for example 'en.php') | 4.7 | all
<html><pre>PAGE_DIR</pre></html> | Directory where pages are stored (normally 'data/settings/pages') | 4.7 | all
<html><pre>THEME</pre></html> | Theme set by the user (for example 'default') | 4.7 | all
<html><pre>THEME_DIR</pre></html> | Complete directory of theme (for example 'data/themes/default') | 4.7 | all
<html><pre>DIRECTION_RTL</pre></html> | Is set to TRUE if an RTL-language is used. | 4.7 | all
<html><pre>PAGE_URL_PREFIX</pre></html> | The URL prefix on the main site for fetching a page (normally '?file=') | 4.7 | all
<html><pre>HOME_PAGE</pre></html> | Seo name (used in URLs) of the first page. | 4.7 | all
<html><pre>MODULE_DIR</pre></html> | The complete directory of the currently active module (for example 'data/modules/blog'). | 4.7 | all
<html><pre>MODULE_SETTINGS_DIR</pre></html> | The complete settings directory of the currently active module (for example 'data/settings/modules/blog'). | 4.7 | all
<html><pre>CURRENT_MODULE_DIR</pre></html> | The directory of the currently active module (for example 'blog') | 4.7 | site
<html><pre>CURRENT_MODULE_PAGE</pre></html> | The current page of the currently active module. | 4.7 | site
<html><pre>CURRENT_PAGE_FILENAME</pre></html> | The complete filename of the current page. | 4.7 | site
<html><pre>CURRENT_PAGE_SEONAME</pre></html> | The complete seoname (used in URLs) of the current page. | 4.7 | site
<html><pre>PAGE_TITLE</pre></html> | The title of the current page | 4.7 | site
<html><pre>ALBUMS_DIR</pre></html> | Complete directory where albums are stored (normally 'data/settings/modules/albums'). | 4.7 | all (specified in albums module)
<html><pre>BLOG_POSTS_DIR</pre></html> | Complete directory where blog posts are stored (normally 'data/settings/modules/blog/posts'). | 4.7 | all (specified in blog module)
<html><pre>BLOG_CATEGORIES_DIR</pre></html> | Complete directory where blog categories are stored (normally 'data/settings/modules/blog/categories'). | 4.7 | all (specified in blog module)
<html><pre>TINYMCE_DIR</pre></html> | Complete directory where TinyMCE files are located (data/modules/tinymce/lib). | 4.7 | all (specified in tinymce module)
<html><pre>WYSIWYG_TEXTAREA_CLASS</pre></html> | This constant is given as HTML class to textarea-elements that should be transformed into a WYSIWYG-editor (TinyMCE by default). | 4.7 | all (specified in tinymce module)