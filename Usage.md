Welcome to the Craft themes wiki. This wiki applies to versions 3.x only. You can find some 2.x documentation [here](https://github.com/ryssbowh/craft-themes/blob/v3/README2.md) and 1.x [here](https://github.com/ryssbowh/craft-themes/blob/v3/README1.md)

## Installation

:warning: If upgrading from 2.x, please read the [breaking changes](https://github.com/ryssbowh/craft-themes/wiki/Developers#breaking-changes)

- run `composer require ryssbowh/craft-themes:^3.0`
- Add the theme installer module to `config/app.php` :
```
use Ryssbowh\CraftThemes\Installer;

return [
    'modules' => [
        'theme-installer' => Installer::class
    ],
    'bootstrap' => ['theme-installer'],
];
```
- Install plugin in control panel
- Install/Create a theme
- Add a rule in the settings to load a theme or set a default theme.
- If you're using the Pro version, your Sections/Category group templates should extend or look like [themed_page](https://github.com/ryssbowh/craft-themes/blob/v3/src/templates/front/themed_page.twig) and render your theme's regions

Be aware of the following rules regarding to install/uninstall themes :

- Uninstalling this plugin will uninstall all themes.
- Disabling this plugin will disable all themes.
- Installing a theme will automatically install this plugin.
- Installing a theme that extends another will automatically install that other theme.
- Disabling a theme will disable all theme that extend from it.
- Uninstalling a theme will permanently delete all its blocks/displays/layouts (Pro edition only) :warning:
- Switching from pro edition to lite edition will permanently delete all blocks/displays/layouts :warning:

## Themes

The Menu item Theming -> Themes displays the list of themes installed on the system and some shortcut links.

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/themes.png)

### Partial themes

A partial theme will not be available to select in the backend, but it can be inherited from. You will see them in the themes list, but won't be able to define blocks/displays for them.

## Basic notions (Pro)

The building of a page is based on the notion of layouts, regions, blocks, view modes and displays (or groups of displays).

**Layouts** are automatically created by the system as you create/delete entry types and anything that can have fields or urls, there are 8 types of layouts :

| Layout type | Associated with | Can have blocks | Can have displays and view modes |
|-------------|-----------------|-----------------|----------------------------------|
| Default     |                 | Yes             | No                               |
| Category    | Category group  | Yes             | Yes                              |
| Entry       | Entry type      | Yes             | Yes                              |
| Global      | Global set      | No              | Yes                              |
| Tag         | Tag group       | No              | Yes                              |
| User        | User            | No              | Yes                              |
| Volume      | Volume          | No              | Yes                              |
| Custom      |                 | Yes             | No                               |

Custom layouts will have to be rendered manually in your templates.

**Regions** they are defined by the theme itself, blocks can be assigned to them.

**Blocks** are defined on the layouts that allow them, they can be assigned to a region of the theme.

**Displays** define how fields and assets are rendered on the front end, each field/asset will have a displayer with some options. This plugin comes with default displayers for each type of craft field and each kind of asset. Displays can be organised in groups.

**View modes** define a set of displayers and options for a layout. Every Layout that can have view modes comes with a default one. This allows you to render an element differently in different parts of the page.

This theme engine comes with default blocks and field/asset displayers, that might not fit your needs. To learn how to define new blocks, field and asset displayers, see the [developers readme](DEVELOPERS.md)

## Rules

Define rules in the settings to load the theme you want according to 4 parameters :
- the current site
- the current language
- the current view port
- the current url path, this can also be a regular expression if enclosed in slashes. example `/^blog*/`. Enter `/` for the homepage.

The first rule that match will define which theme will be used. Organise your rules to have the most specific first.

If no rules match, the default theme will be used.

If no default is set, the theme engine will just not be used and your templates will be loaded from the root templates folder.

![](https://github.com/ryssbowh/craft-themes/blob/a508b401a65f4fb911e620fa07e752f7970162e9/images/rules.png)

### Console/CP requests

If you have templates requested during a CP or Console request for the site mode (`View::TEMPLATE_MODE_SITE`), you must set the Console/CP themes in the rules section if you want your theme to takeover those templates. A good example for that would be emails sent when using the backend or during a queue.

On Craft pro you can specify the setting 'HTML Email Template', this template won't be found in your theme unless the CP requests theme has been set in your rules.

## Blocks (Pro)

The Menu item Theming -> Blocks allows you to drag and drop blocks into the different regions of your Themes :

![](https://github.com/ryssbowh/craft-themes/blob/a508b401a65f4fb911e620fa07e752f7970162e9/images/blocks.png)

Define your blocks for the default layout, from which blocks will be pulled for every layout that doesn't have blocks defined. If you need a different set of blocks for other layouts, you can copy the current layout into another type of layout.

This plugins comes with the following type of blocks :

- Category : choose a category and a view mode to render
- Content : Main content of the page, should be present on each layout
- Current user : Display information about the current user
- Entry : Choose a entry and a view mode to render
- Global : Choose a global set and a view mode to render
- Messages : Renders the session messages stored in 'notice' and 'error' session flash data
- Site name : Displays the site name
- Template : Renders a custom template
- Twig : Renders some custom twig code
- User : Choose a user and a view mode to render
- Login form
- Profile form
- Register form
- Reset password form
- Search form
- Set password form

### Project config

Blocks will be included in the project config, but for the blocks that reference an element the information will not be saved in the project config (because elements are different from an environment to another), those are : Entry, Category and User. Those blocks will need to be resaved in the new environment they are deployed to, to reference the correct element.

### Caching

You can choose a cache strategy for each block which defines how the block is cached. This plugin comes with 3 strategies :

- Global : Will cache the same block for all urls
- Url path : Will cache separately or each url path
- Url path (with query) : Same as above but will also look at the query string

Each of those strategies can be set to cache differently whether the user is logged in or out, or cache differently for each logged in user or their view ports (mobile, tablet or desktop).  
Block caching uses Craft internal cache tagging system so cache will be automatically invalidated when elements used within a block are changed.  

### Content block

The content block is a special case, it will load on the page the displays defined for the associated layout, it should be present on every page.  
:warning: Caching on this block should be done carefully as it will impact all displays. Setting the global strategy for example should be avoided entirely, or you would see the same content for every page.

Setting no cache strategy to the content block will effectively disable the displayer cache.

### Displays (Pro)

The menu item Theming -> display allows you to define new view modes for your layouts and select the displayers for your fields :

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/displays.png)

Choose the theme (if you have several) on the top left hand side, the layout on the left menu, and the view mode tab.

Each displayers will have a different set of options to control the front end display.

Displayers/View modes will be saved in project config.

### Groups

Displays can be grouped together, you can define as many groups as you want. Groups cannot contain groups.

### Field displayers

Some layouts will contain fields that are not Craft fields, they are automatically added by the system, example : "Author" on channels.

Some fields types (Entries, Assets, Users, Categories and Tags) support the display "Rendered as view mode", when this is selected the display of that element's fields will be controlled by the layout associated to that element and the view mode chosen.

Available displayers defined by the system :

| Field type    | displayer                  | Options                                          |
|---------------|----------------------------|--------------------------------------------------|
| Title         | Title                      | html tag, linked to element                      |
| Assets        | Links                      | Label, new tab, download                         |
| Assets        | Rendered (volume layout)   | View mode                                        |
| Assets        | Render file                | Various options for each kind of file, see below |
| Assets        | Slick Carousel             | View mode, most of slick options                 |
| Category      | Label                      |                                                  |
| Category      | Links                      | Label, new tab                                   |
| Category      | Rendered (category layout) | View mode                                        |
| Category      | Slick Carousel             | View mode, most of slick options                 |
| Checkboxes    | Label                      |                                                  |
| Colour        | Default                    |                                                  |
| Date          | Date                       | Predefined or custom format                      |
| Date          | Date and time              | Predefined or custom format                      |
| Date          | Time ago                   |                                                  |
| Dropdown      | Label                      |                                                  |
| Email         | Email                      | Output as link                                   |
| Entries       | Links                      | Label, new tab                                   |
| Entries       | Rendered (entry layout)    | View mode                                        |
| Entries       | Slick Carousel             | View mode, most of slick options                 |
| Matrix        | Default                    |                                                  |
| Matrix        | Slick Carousel             | Most of slick options                            |
| Multi select  | Label                      |                                                  |
| Number        | Default                    | Decimals, Show prefix/suffix                     |
| Plain text    | Full                       |                                                  |
| Plain text    | Truncated                  | Limit, ellipsis, link to entry                   |
| Radio buttons | Label                      |                                                  |
| Lightswitch   | Label                      |                                                  |
| Table         | Default                    |                                                  |
| Tag           | Label                      |                                                  |
| Tag           | Rendered (tag layout)      | View mode                                        |
| Tag           | Slick Carousel             | View mode, most of slick options                 |
| Time          | Time                       | Predefined or custom format                      |
| Url           | Link                       | New tab, label                                   |
| Users         | Default                    | Show firstname/surname/email, link email         |
| Users         | Rendered (user layout)     | View mode                                        |
| Users         | Slick Carousel             | View mode, most of slick options                 |

### File displayers

File displayers control how assets are rendered, you can choose different displayers for different asset types. They can be set when an asset field has the display "Render file", or when the "file" field of a volume layout has the displayer "File" :

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/files.png)

Available displayers defined by the system :

| File type  | displayer       | Options                                       |
|------------|-----------------|-----------------------------------------------|
| Audio      | Html audio      | Show controls, muted, autoplay                |
| HTML       | Iframe          | Width, height                                 |
| HTML       | Raw             |                                               |
| HTML       | Code            |                                               |
| image      | Full image      |                                               |
| Image      | Image transform | Transform or custom, sizes (srcset)           |
| Javascript | Raw             |                                               |
| Javascript | Code            |                                               |
| PHP        | Raw             |                                               |
| PHP        | Code            |                                               |
| JSON       | Raw             |                                               |
| JSON       | Code            |                                               |
| Text       | Raw             |                                               |
| Text       | Code            |                                               |
| Video      | HTML Video      | Width, height, show controls, muted, autoplay |
| XML        | Raw             |                                               |
| XML        | Code            |                                               |

Every file type will also have the displayer "Link to asset" available, with options label, new tab and download.

### Caching

Displayer caching is configured by the [Content block cache](https://github.com/ryssbowh/craft-themes/wiki/Blocks-(Pro)#content-block) if it's enabled, the html output of each displayers will be stored in cache for faster execution.

Displayer caching uses Craft internal cache tagging system so cache will be automatically invalidated when displayers/fields/view modes are changed.

## Reinstall data (Pro)

If something looks off in the displays, you can always reinstall the themes data in the plugin settings. This will create missing fields/displayers for all themes and elements (entry types, category groups etc), and delete the orphans.

## Console commands

Caching:  
`craft invalidate-tags/themes::blocks` : Clears all block cache (Pro)  
`craft invalidate-tags/themes::rules` : Clears rules cache  
`craft invalidate-tags/themes::displayers` : Clears displayers cache (Pro)  
`craft invalidate-tags/themes::eagerLoad` : Clears eager loading maps cache (Pro)  
`craft invalidate-tags/themes::templates` : Clears templates resolution cache (Pro)  
`craft themes/install` : Reinstall all themes data (layouts etc) (Pro)

Classes creation :  
`craft themes/create/theme` : Creates a new theme  
`craft themes/create/block` : Creates a new block for a theme  
`craft themes/create/block-provider` : Creates a new block provider class for a theme  
`craft themes/create/field-displayer` : Creates a new field displayer for a theme  
`craft themes/create/file-displayer` : Creates a new file displayer for a theme  

Scss :  
`craft clear-caches/themes-scss-cache` : Clear inline (templates) scss cache  
`craft themes/scss/compile theme-handle src-file dest-file` : Compile a scss file

## Caching

There are several layers of caching in this plugin, which should all be enabled on production environments for faster execution :
- Template resolution cache, helps loading the correct templates faster. (Pro)
- Eager loading cache, keep in cache view mode eager loading maps. (Pro)
- Rules cache, keeps in cache which theme to use for which url
- [Displayer caching](https://github.com/ryssbowh/craft-themes/wiki/Displays-(Pro)#caching) (Pro)
- [Block caching](https://github.com/ryssbowh/craft-themes/wiki/Blocks-(Pro)#caching) (Pro)

## User Preferences (Pro)

You'll find two new user preferences :
- Show templates suggestions and available variables on the front end
- Show some shortcuts on layouts for quick links to edit elements and layouts

## Control Panel shortcuts (Pro)

If enabled in the settings (enabled by default) you will see some shortcuts (displays and blocks) on element edit pages (entries, users, assets, globals, categories) :

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/cp-shortcuts.png)

## Scss

This plugin has an integrated Php Scss compiler allowing you to define scss asset bundles or compile scss directly in your templates.  
The compiler has a builtin inheritance system, allowing you to import scss and reference asset files from parent themes.
See the [Developers documentation](https://github.com/ryssbowh/craft-themes/wiki/Developers#scss-compiling) for usage.