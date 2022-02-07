## Installation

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
- Uninstalling a theme will permanently delete all its blocks/displays/layouts (Pro version only) :warning:
- Switching from pro edition to lite edition will permanently delete all blocks/displays/layouts :warning:

## Themes

The Menu item Theming -> Themes displays the list of themes installed on the system and some shortcut links.

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/themes.png)

### Partial themes

A partial theme will not be available to select in the backend, but it can be inherited from. You will see them in the themes list, but won't be able to define blocks/displays for them.

## Basic notions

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

## Console commands

Caching:  
`craft invalidate-tags/themes::blocks` : Clears all block cache (Pro version)  
`craft invalidate-tags/themes::rules` : Clears rules cache  
`craft invalidate-tags/themes::displayers` : Clears displayers cache (Pro version)  
`craft invalidate-tags/themes::eagerLoad` : Clears eager loading maps cache (Pro version)  
`craft invalidate-tags/themes::templates` : Clears templates resolution cache (Pro version)  
`craft themes/install` : Reinstall all themes data (layouts etc) (Pro version)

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
- Template resolution cache, helps loading the correct templates faster. (Pro version)
- Eager loading cache, keep in cache view mode eager loading maps. (Pro version)
- Rules cache, keeps in cache which theme to use for which url
- [Displayer caching](https://github.com/ryssbowh/craft-themes/wiki/Displays-(Pro)#caching) (Pro version)
- [Block caching](https://github.com/ryssbowh/craft-themes/wiki/Blocks-(Pro)#caching) (Pro version)

## User Preferences (Pro)

You'll find two new user preferences :
- Show templates suggestions and available variables on the front end
- Show some shortcuts on layouts for quick links to edit elements and layouts

## Control Panel shortcuts (pro)

If enabled in the settings (enabled by default) you will see some shortcuts (displays and blocks) on element edit pages (entries, users, assets, globals, categories) :

![](https://raw.githubusercontent.com/ryssbowh/craft-themes/v3/images/cp-shortcuts.png)

## Scss

This plugin has an integrated Php Scss compiler allowing you to define scss asset bundles or compile scss directly in your templates.  
The compiler has a builtin inheritance system, allowing you to import scss and reference asset files from parent themes.
See the [Developers documentation](DEVELOPERS.md#scss-compiling) for usage.