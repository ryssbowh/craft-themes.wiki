Welcome to the Craft themes wiki. This wiki applies to versions 3.x only. You can find some 2.x documentation [here](https://github.com/ryssbowh/craft-themes/blob/v3/README2.md) and 1.x [here](https://github.com/ryssbowh/craft-themes/blob/v3/README1.md)

## Installation

:warning: If upgrading from 2.x, please read the breaking changes [below](#update-from-2x-breaking-changes)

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

## Update from 2.x breaking changes

- Main themes plugin class must inherit `Ryssbowh\CraftThemes\base\ThemePlugin`
- Requires Craft 3.7 (3.5 and 3.6 support is dropped due to issues that won't be fixed on those versions)
- Requires PHP 7.3 or higher
- Requires PHP Intl extension

## Example of themes

_Contact us if you'd like to list your themes here_

- [Bootstrap theme](https://github.com/ryssbowh/bootstrap-theme)