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

This theme engine comes with default blocks and field/asset displayers, that might not fit your needs. To learn how to define new blocks, field and asset displayers, see the [developers wiki](https://github.com/ryssbowh/craft-themes/wiki/Developers)