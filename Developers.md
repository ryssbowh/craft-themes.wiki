## Update from 2.0

### Deprecated

The following twig variables are deprecated and will be removed in a future version :

`themesRegistry` : `Ryssbowh\CraftThemes\services\ThemesRegistry` instance  
`theme` : Current theme instance.

Use this instead :  
`craft.themes.registry`  
`craft.themes.current`

## Themes

### Inheritance

Themes can extend each other with the method `getExtends(): string` of their main class.  
Parent themes will be installed automatically when installing a theme in the backend, just make sure they are required in the composer.json of the child theme.

### Assets (images, fonts etc)

Assets can be inherited through the twig function `theme_url`.  
If you have an `image.jpg` defined in your theme in the `images` folder, you can publish it with `theme_url('images/image.jpg')`  

If you require an asset and the file is not present in your theme, it will look in the parent theme (if defined).

This inheritance can be disabled with the property `$inheritsAssets` of your theme class.

### Partial themes

Define a partial theme with the method `isPartial(): bool` of the plugin class.

### Regions

Regions are defined in the `defineRegions(): array` method of the themes, by default this returns `null` which means the regions will be inherited from the parent theme.  
The method must return this structure :
```
[
    [
        'handle' => 'region1-handle',
        'name' => 'Region 1',
        'width' => '100%'
    ],
    [
        'handle' => 'region2-handle',
        'name' => 'Region 2',
        'width' => '100%'
    ]
]
```
Where `width` will be used to render the region in the control panel blocks page.

### Creating a new Theme

Create a new plugin (following the Craft [documentation](https://craftcms.com/docs/3.x/extend/plugin-guide.html)), its main class must extend `Ryssbowh\CraftThemes\base\ThemePlugin`.

You could for example create a `themes` folder at the root, and add it as a composer repository by adding to the root `composer.json` :

```
"repositories": [
    {
        "type": "path",
        "url": "themes/*",
        "options": {
            "symlink": true
        }
    }
]
```
Or you could use the creator command: `craft themes/create/theme name handle [namespace] [className] [folder=themes]`. You would still need to modify your root `composer.json` to reference the `folder` passed to that command.

You can then require your theme as any other package.

:warning: Changes in 3.1.0 :
The folder is now a Themes setting, this `folder` argument of the above command will default to it.

### Asset Bundles

Asset bundles can be defined in your theme class, in the `$assetBundles` property, it's an array indexed by the url path :
```
[
    '*' => [
        CommonAssets::class
    ],
    'blog' => [
        BlogAssets::class
    ],
    '/^blog*$/' => [
        BlogAssets::class
    ],
    '/' => [
        HomeAssets::class
    ]
]
```

Bundle assets will be registered automatically on the view if this theme is loaded for that url, the '\*' array will be registered on every request.

By default, parent theme bundles will also be registered. This can be disabled with the property `$inheritsAssetBundles` of your theme class.

### Setting theme manually

You can set a theme manually on the theme registry : `Themes::$plugin->registry->setCurrent('theme-handle')`. Because Template roots can only be registered once on Craft, you **must** do this before the View template roots are registered for the mode site (`View::TEMPLATE_MODE_SITE`) or an exception will be thrown.

## Layouts (Pro)

Templates are created by the system automatically, their types as mentioned in this wiki are as follows :

- Default : `default` <del>or `LayoutService::DEFAULT_HANDLE`</del> (removed in 3.1.0)
- Entry types : `entry` <del>or `LayoutService::ENTRY_HANDLE`</del> (removed in 3.1.0)
- Category groups : `category` <del>or `LayoutService::CATEGORY_HANDLE`</del> (removed in 3.1.0)
- Global sets : `global` <del>or `LayoutService::GLOBAL_HANDLE`</del> (removed in 3.1.0)
- Tag groups : `tag` <del>or `LayoutService::TAG_HANDLE`</del> (removed in 3.1.0)
- Users : `user` <del>or `LayoutService::USER_HANDLE`</del> (removed in 3.1.0)
- Volumes : `volume` <del>or `LayoutService::VOLUME_HANDLE`</del> (removed in 3.1.0)
- Custom : `custom` <del>or `LayoutService::CUSTOM_HANDLE`</del> (removed in 3.1.0)
- Products: 'products' (added in 3.1.0)
- Variants: 'variants' (added in 3.1.0)

### Custom layouts

You can add a custom layout programmatically by doing :

```
$layout = Themes::$plugin->layouts->createCustom([
    'name' => 'My Layout',
    'elementUid' => 'handle',
    'themeHandle' => 'theme-handle'
]);
$layout->blocks = $someBlocks;
Themes::$plugin->layouts->save($layout);
//Or copy an existing one
$defaultLayout = Themes::$plugin->layouts->getDefault('theme-handle');
$layout = Themes::$plugin->layouts->copyIntoCustom($defaultLayout, 'name', 'handle');
```
Render it :
```
{% set layout = craft.themes.layouts.getCustom(craft.themes.current, 'handle') %}
{{ layout.renderRegions()|raw }}
```
And delete it :
```
Themes::$plugin->layouts->deleteCustom($layout);
```
To render the content block for a custom template, follow the block template precedence described [below](#templating-pro).

### Define new layouts types

This was added in 3.1.0.

You can define new layout types by responding to the following event which registers a new type asociated to a class :

```
Event::on(LayoutService::class, LayoutService::EVENT_REGISTER_TYPES, function (RegisterLayoutTypesEvent $e) {
    $e->register('my-layout-type', MyLayout::class);
});
```
### Define new layouts

This was added in 3.1.0.

You may also need to register new available layouts. This is used when layouts are rebuilt, you should add to this event every layout you need not deleted, layouts should be created but not saved as the system will create the displays for it automatically, and save the layout :

```
Event::on(LayoutService::class, LayoutService::EVENT_AVAILABLE_LAYOUTS, function (AvailableLayoutsEvent $e) {
    $layout = Themes::$plugin->layouts->create([
        'type' => 'my-layout-type',
        'elementUid' => $uid,
        'themeHandle' => $e->themeHandle
    ]);
    $e->layouts[] = $layout;
});
```

### Resolve the layout on a web request

This was added in 3.1.0.

The layout associated with the current request is resolved by the system, if you add your own layouts in a custom plugin you may need to change this resolution, there's an event for that :

```
Event::on(LayoutService::class, LayoutService::EVENT_RESOLVE_REQUEST_LAYOUT, function (ResolveRequestLayoutEvent $e) {
    //$e->element is the element resolved by Craft for the current request (entry, product, category)
    //$e->theme is the current theme
    $e->layout = //Fetch your layout here
});
```

## Blocks (Pro)

Blocks are provided by a block provider, each provider can define several blocks. This plugin comes with two providers : `System` and `Forms`.

### Registering a new provider

Listen to the `EVENT_REGISTER_BLOCK_PROVIDERS` event of the `BlockProvidersService` class :

```
Event::on(BlockProvidersService::class, BlockProvidersService::EVENT_REGISTER_BLOCK_PROVIDERS, function (RegisterBlockProvidersEvent $event) {
    $event->add(new SystemBlockProvider);
});
```

Your block provider class must implements `BlockProviderInterface`. Blocks defined by the providers are defined in their `$_definedBlocks` attribute.

An exception will be thrown if you register a provider which handle is already registered.

### Modifying a provider's blocks

You can modify blocks provided by a provider by responding to an event :

```
Event::on(SystemBlockProvider::class, BlockProviderInterface::EVENT_REGISTER_BLOCKS, function (RegisterBlockProviderBlocks $event) {
    $event->blocks[] = MyBlock::class;
});
```

An exception will be thrown if you register 2 blocks with the same handle within a provider.

### Defining new blocks

New block classes must implements `BlockInterface`, the model `Block` should be used to extend from.  
You can override the `getOptionsModel` method to define more options.

Validating your options and saving them will be handled automatically, as long as you have defined rules in your block options class.

Blocks use [configurable options](#configurable-options).

:warning: Blocks handles can only contain letters, numbers and hyphens.

### Creating/Deleting blocks programmatically

Example :

```
$defaultLayout = Themes::$plugin->layouts->getDefault('theme-handle');
$block = Themes::$plugin->blocks->createBlock([
    'provider' => 'system',
    'handle' => 'content'
]);
$defaultLayout->addBlock($block, 'region-handle');
Themes::$plugin->layouts->save($defaultLayout);

//This works too :

$defaultLayout = Themes::$plugin->layouts->getDefault('theme-handle');
$block = Themes::$plugin->blocks->createBlock([
    'provider' => 'system',
    'handle' => 'content',
    'region' => 'region-handle',
    'layout' => $defaultLayout
]);
Themes::$plugin->blocks->save($block);
```

## Fields (Pro)

There are 23 types of fields defined by this plugin.

18 custom fields, created by this plugin, which can have their own displayers :

- Author : handles the author of an entry
- File : handles the file of an asset
- TagTitle : handles the title for a tag
- Title : handles the title of an entry/category
- PostDate : handles the postDate attribute for entries
- DateCreated
- DateUpdated
- ExpiryDate: Added in 3.1.0 
- LastLoginDate : For users only
- UserFirstName : For users only
- UserLastName : For users only
- UserUsername : For users only
- UserPhoto : For users only
- UserEmail : For users only
- ElementUrl : handles the url for entries/categories/products
- Missing: Handle all missing fields when they are deleted from the system. Added in 3.1.0

Commerce (added in 3.1.0):
- AllowedQty
- Dimensions
- Price
- Sku
- Stock
- Variants
- Weight

And 5 that handle Craft fields, those can't have their own displayers. Their displayers will display the Craft field associated with them :

- CraftField : Handles all Craft fields except Matrix, Table and Super Table
- Matrix : handles Craft matrix fields
- <del>MatrixField : Handles the fields within a matrix</del> deleted in 3.1.0
- Table : handles Craft table fields
- TableField : Handles the fields within a table field. This transform table fields columns in proper fields
- SuperTable: Added in 3.1.0

A field displayer defines how a field is rendered on the front end, each field displayer will handle one type of field. This is controlled by the method `getFieldTarget(): string` which will return either the class of the Craft field this displayer can handle, or the class of the themes field (like `Title`, `Author` etc).

### Define a new field

Register your php field class (implementing `FieldInterface`) by responding to the event :

```
Event::on(FieldsService::class, FieldsService::EVENT_REGISTER_FIELDS, function (RegisterFieldsEvent $event) {
    $event->register(MyField::class);
});
```
Custom fields (any field that doesn't extend from `CraftField`) can be created automatically on layouts if you return true to the method `shouldExistOnLayout(LayoutInterface $layout)`. By default this method returns false.  
This method won't have any effect for fields that extends `CraftField`, as they will be created automatically (assuming a Craft field exists on the category group/entry type).

If your field is "complex" (has sub fields for example), you may need a bespoke Vue component to render it in CP :

To hook in the backend Vue system, register a js file with a bundle :
```
Event::on(CpDisplayController::class, CpDisplayController::EVENT_REGISTER_ASSET_BUNDLES, function (RegisterBundles $event) {
    $event->bundles[] = MyBundle::class;
});
```
In 3.1.0 this bundle should depend on `Ryssbowh\CraftThemes\assets\VueAssets`.

<del>Your javascript must respond to the event `register-fields-components` and add your component and clone function to the `event.detail` variable.</del>

Change in 3.1.0 :

Your javascript must register an object to `window.CraftThemes.fieldComponents` :

```
import Matrix from './components/Matrix.js'; //Regular Vue component

window.CraftThemes.fieldComponents['matrix'] = {
    component : Matrix,
    clone: function (field, app) {
        let newField = merge({}, field);
        for (let i in field.types) {
            for (let j in field.types[i].fields) {
                newField.types[i].fields[j] = app.config.globalProperties.cloneField(field.types[i].fields[j]);
            }
        }
        return newField;
    }
}
```

Examples [here](https://github.com/ryssbowh/craft-themes/blob/v3/vue/src/fields/main.js)

You may also need to modify displayers so that they can handle your field :

```
Event::on(UrlLink::class, FieldDisplayerService::EVENT_REGISTER_FIELD_TARGETS, function (RegisterDisplayerTargetsEvent $event) {
    $event->targets[] = MyField::class;
});
```

### Rebuild layouts in your custom plugin

This was added in 3.1.0.

If you create a custom plugin that registers fields, you will need the layouts rebuilt whenever your plugin is installed/uninstalled, subscribe to the following event to mark your plugin as being related to themes and layouts will be rebuilt automatically :

```
Event::on(Themes::class, Themes::EVENT_RELATED_PLUGINS, function (RelatedPluginsEvent $e) {
    $e->add('my-plugin-handle');
})
```

## Field displayers (Pro)

### Define a new displayer

:warning: Displayers handles can only contain letters, numbers and hyphens.

Register your displayer by listening to the event :

```
Event::on(FieldDisplayerService::class, FieldDisplayerService::EVENT_REGISTER_DISPLAYERS, function (RegisterFieldDisplayerEvent $event) {
    $event->register(MyFieldDisplayer::class);
});
```

Your field displayer class must implements `FieldDisplayerInterface` class (`FieldDisplayer` model should be used to extend from) and define the field it can handle in its `getFieldTargets` method. 

Displayers use [configurable options](#configurable-options).

## Modify default displayer

Set the default displayer for a field:

```
Event::on(Title::class, FieldDisplayerService::EVENT_DEFAULT_DISPLAYER, function (RegisterFieldDefaultDisplayerEvent $event) {
    $event->default = 'displayer-handle';
});
```
Note that this won't have any effect on fields already installed.

### Date/Time displayers

This plugin works with the intl extension for all displayers handling date/time. All formats are expected to be in [icu](https://unicode-org.github.io/icu/userguide/format_parse/datetime/).

When outputing a date value in templates, you can use the `format_datetime` filter :

```
{{ date|format_datetime(pattern=format,locale=craft.app.locale) }}
```

## File displayers (Pro)

A file displayer defines how an asset file is rendered on the front end. Each displayer can handle one or several asset kinds.

:warning: Displayers handles can only contain letters, numbers and hyphens.

### Define a new displayer

Register your displayer by listening to the `EVENT_REGISTER_DISPLAYERS` event of the `FileDisplayerService` class :

```
Event::on(FileDisplayerService::class, FileDisplayerService::EVENT_REGISTER_DISPLAYERS, function (RegisterFileDisplayerEvent $event) {
    $event->register(MyFileDisplayer::class);
});
```

Your file displayer class must extend the `FileDisplayerInterface` class (`FileDisplayer` model should be used to extend from) and define one or several asset kinds in the `getKindTargets` method. The '\*' can be used to indicate this displayer can handle all asset kinds.  

Displayers use [configurable options](#configurable-options).

### Modify kind targets

You can change which kinds a displayer can handle :
```
Event::on(Code::class, FileDisplayerService::EVENT_KIND_TARGETS, function (RegisterDisplayerTargetsEvent $e) {
    $e->targets[] = 'audio';
});
```
And modify default displayers :
```
Event::on(FileDisplayerService::class, FileDisplayerService::EVENT_DEFAULT_DISPLAYERS, function (RegisterFileDefaultDisplayerEvent $e) {
    $e->defaults['audio'] = 'my-displayer-handle';
});
```

## Configurable options

Many classes (field/file displayers, blocks, cache strategies) use configurable options, a class that allow modifications of options and how they are rendered in CP by other modules.  
A configurable options class must define `defineOptions(): array` and `defineDefaultValues(): array`.

These are the allowed field types that must be referenced in the `field` attribute of an option definition, they control how the option is rendered in CP :
- checkboxes
- color
- date
- datetime
- lightswitch
- multiselect
- radio
- select
- text
- textarea
- time
- elements : select an element (user, entry, category or asset) through a modal, and a view mode for each
- fetchviewmode : fetch view modes for a layout type and current theme and an optional element. Displays a select
- filedisplayers : File displayers options for each asset kind

They all have different options, see [here](https://github.com/ryssbowh/craft-themes/tree/v3/vue/src/forms)

You can add/remove/change options by responding to the options definitions event :

```
Event::on(AssetLinkOptions::class, AssetLinkOptions::EVENT_OPTIONS_DEFINITIONS, function (DefinableOptionsDefinitions $e)) {
    $e->definitions['newOption'] = [
        'field' => 'text',
        'label' => 'My new option',
        'required' => true,
        'type' => 'number',
        'min' => 10,
        'step' => 1
    ];
    $e->defaultValues['newOption'] = 56;
}
``` 
If you need to define validation rules as well :
```
Event::on(AssetLinkOptions::class, AssetLinkOptions::EVENT_DEFINE_RULES, function (DefineRulesEvent $e)) {
    $e->rules[] = ['newOption', 'required'];
    $e->rules[] = ['newOption', 'double'];
}
```
:warning: Options definitions must not fetch layouts/displays/view modes from database, or the installation may fail.  
:warning: Changing an renderable object (displayer, block etc) options may break its rendering, generally if you modify such options it's safe to assume that you'd also need to write a template for it.

### New Vue component

If you need to define a new Vue form field component, register an asset bundle :
```
Event::on(CpDisplayController::class, CpDisplayController::REGISTER_ASSET_BUNDLES, function (RegisterBundles $event) {
    $event->bundles[] = MyBundle::class;
});
//or
Event::on(CpBlocksController::class, CpBlocksController::REGISTER_ASSET_BUNDLES, function (RegisterBundles $event) {
    $event->bundles[] = MyBundle::class;
});
```
In 3.1.0 this bundle should depend on `Ryssbowh\CraftThemes\assets\VueAssets`.

<del>Your javascript must respond to the event `register-form-fields-components` and add your component `event.detail` variable.</del>
<del>```
import MyFieldComponent from './myFieldComponent';

document.addEventListener("register-form-fields-components", function(e) {
    event.details['my-field'] = MyFieldComponent;
});
```
</del>

Change in 3.1.0 :

Your javascript must register an object to `window.CraftThemes.formFieldComponents` :

```
import MyFieldComponent from './myFieldComponent';

window.CraftThemes.formFieldComponents['my-field`] = MyFieldComponent;
```

You can now use `my-field` as a value for the `field` argument of any field definition. Your component will receive these 4 props :
```
value
definition: Object
errors: Array
name: String
```

## Templating (Pro)

Templates are inherited, so if you call a template that isn't defined in your theme but exist in a parent theme, the parent template will be loaded.  
Each theme defines a templates folder in its `getTemplatesFolder()` method which is relative to the theme base path. By default this equals to `templates`.

There are two ways to render layouts: regions or displays. The method `Layout::render(Element $element, string $viewMode)` will render the displays, the other `$layout->renderRegions()` the regions.  
Rendering the regions will call a special template defined by the theme in `ThemePlugin::getRegionsTemplate()`, by default this equals to `regions`.

You can set any templates to your category groups and sections, if a layout matches for that request, the layout associated will be added to the variables. In your template you simply need to call `{{ layout.renderRegions()|raw }}`. The view mode for such a request is always the default one.  
For convenience a default page template is defined in this plugin : `themed_page`, see [here](https://github.com/ryssbowh/craft-themes/blob/v3/src/templates/front/themed_page.twig), this template could be used in every section/category, and can be overridden.

Each element of the page (layouts, regions, blocks, field and file displayers) templates can be overridden by your themes using a specific folder structure that allows much granularity. These folder structures are defined below, they are ordered from most to less specific where the most specific will be loaded first if found.

The following variables mentioned in folder structures are defined as :
- `{type}`: The layout type, `user`, `tag`, `category`, `global`, `entry`, `volume` or `custom`
- `{viewMode}`: The rendered view mode's handle

### User/Tag/Volume/Global/Category/Custom layouts

The mentionned `key` variable is defined as such :
- For a user: `user`
- For a category/volume/tag/global layout it will be the handle of the associated category group/volume/tag group/global set
- For a custom layout, the handle of the layout

**Rendering layouts (displays mode):**
```
layouts/{type}_{key}_{viewMode}.twig
layouts/{type}_{key}.twig
layouts/{type}.twig
layouts/layout.twig
```
**Rendering regions:**
```
regions/{type}_{key}_region-{handle}.twig
regions/{type}_{key}_region.twig
regions/{type}_region-{handle}.twig
regions/{type}_region.twig
regions/region-{handle}.twig
regions/region.twig
```
Where `{handle}` is the region's handle

**Rendering blocks:**
```
blocks/{type}_{key}_{region}_{handle}.twig
blocks/{type}_{key}_{handle}.twig
blocks/{type}_{handle}.twig
blocks/{handle}.twig
```
Where `{handle}` is the machine name of the block. A block `latestBlogs` of a provider `system` will be `system-latestBlogs`  
Where `{region}` is the handle of the region the block is in

**Rendering fields:**
```
fields/{type}_{key}_{viewMode}_{displayer}_{field}.twig
fields/{type}_{key}_{viewMode}_{displayer}.twig
fields/{type}_{key}_{displayer}_{field}.twig
fields/{type}_{key}_{displayer}.twig
fields/{type}_{displayer}_{field}.twig
fields/{type}_{displayer}.twig
fields/{displayer}_{field}.twig
fields/{displayer}.twig
```
Where `{displayer}` is the handle of the field displayer.  
Where `{field}` is the handle of the field.

**Rendering files:**
```
files/{type}_{key}_{viewMode}_{displayer}_{field}.twig
files/{type}_{key}_{viewMode}_{displayer}.twig
files/{type}_{key}_{displayer}_{field}.twig
files/{type}_{key}_{displayer}.twig
files/{type}_{displayer}_{field}.twig
files/{type}_{displayer}.twig
files/{displayer}_{field}.twig
files/{displayer}.twig
```
Where `{displayer}` is the handle of the file displayer.  
Where `{field}` is the handle of the field.  

**Rendering groups:**
```
groups/{type}_{key}_{viewMode}_group-{handle}.twig
groups/{type}_{key}_{viewMode}_group.twig
groups/{type}_{key}_group-{handle}.twig
groups/{type}_{key}_group.twig
groups/{type}_group-{handle}.twig
groups/{type}_group.twig
groups/group-{handle}.twig
groups/group.twig
```
Where `{handle}` is the group's handle.

### Entry layouts

Entry layouts are a special case, they will define more templates as they define two keys, `{section}` the handle of the section, and `{entryType}` the handle of the entry type.

**Rendering layouts (displays mode):**
```
layouts/{type}_{section}-{entryType}_{viewMode}.twig
layouts/{type}_{section}_{viewMode}.twig
layouts/{type}_{section}-{entryType}.twig
layouts/{type}_{section}.twig
layouts/{type}.twig
layouts/layout.twig
```
**Rendering regions:**
```
regions/{type}_{section}-{entryType}_region-{handle}.twig
regions/{type}_{section}_region-{handle}.twig
regions/{type}_{section}-{entryType}_region.twig
regions/{type}_{section}_region.twig
regions/{type}_region-{handle}.twig
regions/{type}_region.twig
regions/region-{handle}.twig
regions/region.twig
```
Where `{handle}` is the region's handle

**Rendering blocks:**
```
blocks/{type}_{section}-{entryType}_{region}_{handle}.twig
blocks/{type}_{section}_{region}_{handle}.twig
blocks/{type}_{section}-{entryType}_{handle}.twig
blocks/{type}_{section}_{handle}.twig
blocks/{type}_{handle}.twig
blocks/{handle}.twig
```
Where `{handle}` is the machine name of the block. A block `latestBlogs` of a provider `system` will be `system-latestBlogs`  
Where `{region}` is the handle of the region the block is in

**Rendering fields:**
```
fields/{type}_{section}-{entryType}_{viewMode}_{displayer}_{field}.twig
fields/{type}_{section}_{viewMode}_{displayer}_{field}.twig
fields/{type}_{section}-{entryType}_{viewMode}_{displayer}.twig
fields/{type}_{section}_{viewMode}_{displayer}.twig
fields/{type}_{section}-{entryType}_{displayer}_{field}.twig
fields/{type}_{section}_{displayer}_{field}.twig
fields/{type}_{section}-{entryType}_{displayer}.twig
fields/{type}_{section}_{displayer}.twig
fields/{type}_{displayer}_{field}.twig
fields/{type}_{displayer}.twig
fields/{displayer}_{field}.twig
fields/{displayer}.twig
```
Where `{displayer}` is the handle of the field displayer.  
Where `{field}` is the handle of the field.

**Rendering files:**
```
files/{type}_{section}-{entryType}_{viewMode}_{displayer}_{field}.twig
files/{type}_{section}_{viewMode}_{displayer}_{field}.twig
files/{type}_{section}-{entryType}_{viewMode}_{displayer}.twig
files/{type}_{section}_{viewMode}_{displayer}.twig
files/{type}_{section}-{entryType}_{displayer}_{field}.twig
files/{type}_{section}_{displayer}_{field}.twig
files/{type}_{section}-{entryType}_{displayer}.twig
files/{type}_{section}_{displayer}.twig
files/{type}_{displayer}_{field}.twig
files/{type}_{displayer}.twig
files/{displayer}_{field}.twig
files/{displayer}.twig
```
Where `{displayer}` is the handle of the file displayer.  
Where `{field}` is the handle of the field.

**Rendering groups:**
```
groups/{type}_{section}-{entryType}_{viewMode}_group-{handle}.twig
groups/{type}_{section}_{viewMode}_group-{handle}.twig
groups/{type}_{section}-{entryType}_{viewMode}_group.twig
groups/{type}_{section}_{viewMode}_group.twig
groups/{type}_{section}-{entryType}_group-{handle}.twig
groups/{type}_{section}_group-{handle}.twig
groups/{type}_{section}-{entryType}_group.twig
groups/{type}_{section}_group.twig
groups/{type}_group-{handle}.twig
groups/{type}_group.twig
groups/group-{handle}.twig
groups/group.twig
```
Where `{handle}` is the group's handle.  

### Events

More templates and variables can be defined by listening to events on the `ViewService` class :

- Layouts : event `BEFORE_RENDERING_LAYOUT`  
- Files : event `BEFORE_RENDERING_FILE`  
- Fields : event `BEFORE_RENDERING_FIELD`  
- Blocks : event `BEFORE_RENDERING_BLOCK`  
- Regions : event `BEFORE_RENDERING_REGION`  
- Groups : event `BEFORE_RENDERING_GROUP`  

Example :

```
Event::on(ViewService::class, ViewService::BEFORE_RENDERING_FILE, function (RenderEvent $event) {
    $event->prependTemplate('myTemplate')
        ->addVariable('myVar', 'myValue');
});
```

Those events can also be used to modify elements's classes and attributes :

```
Event::on(ViewService::class, ViewService::BEFORE_RENDERING_FILE, function (RenderEvent $event) {
    $e->variables['classes']->add(['my-class', 'my-other-class']);
    $e->variables['attributes']->add('id', 'my-id');
    $e->variables['containerClasses']->add('container-class');
    $e->variables['containerAttributes']->add('id', 'container-id');
    $e->variables['labelClasses']->remove('label-class');
    $e->variables['labelAttributes']->remove('label-id');
});
```
Or to skip the rendering of any element :
```
Event::on(ViewService::class, ViewService::BEFORE_RENDERING_FILE, function (RenderEvent $event) {
    $event->render = false;
});
```

### Theme preferences (Pro)

Each Theme can define default classes and attributes for each layout/block/field/file/group/region by defining a [preference class](https://github.com/ryssbowh/craft-themes/blob/v3/src/base/ThemePreferences.php).  
To override the preferences for your theme, override the method `getPreferencesModel(): ThemePreferencesInterface` of its main class.

### Root templates folder

:warning: It is recommended to not use the root `templates` folder when using themes, if some templates are defined both in this folder and in a theme, the root templates folder will take precedence.

:warning: A theme **can't** override templates that have a namespace (ie other plugin templates), unless they register their templates roots with the '' (empty string) key.

## Eager loading (Pro)

When a view mode is rendered the eager load map will be built to eager load every possible field on that view mode. The map will also contain nested view modes fields (displayers that render other layouts/view modes) and assets transforms. This map will be stored in cache.  

The cache is enabled when devMode is off and can be cleared with the following command : `./craft invalidate-tags/themes::eagerLoad`, it will be automatically cleared for the relevant view modes when anything is changed in them.

Eager loading will nest until 5 levels, after that it will stop.  
Example :
- View mode 'default' :
    - field entries pointing to view mode 'small' : level 1
- View mode 'small'
    - Field categories pointing to view mode 'featured' : Level 2
- View mode 'featured' :
    - Field assets : Level 3

Settings can be controlled by creating the `config/themes.php` file :

```
<?php 

return [
    'eagerLoad' => false,
    'eagerLoadingCache' => false,
    'maxEagerLoadLevel' => 10
];
```
:warning: All the templates defined by this plugin expect fields to be eager loaded, switching off that feature could result in lots of extra n+1 queries (especially if your displayer cache is off).

## Twig

Available variables :

`craft.themes.layouts` : Layouts service  
`craft.themes.viewModes` : View mode service  
`craft.themes.registry` : Theme registry  
`craft.themes.view` : Theme view service  
`craft.themes.current` : Current theme

Array test : `{% if variable is array %}`  
Instance test : `{% if variable is instanceof %}` (Added in 3.1.0)  
Numeric test : `{% if variable is numeric %}` (Added in 3.1.0)

## Aliases

5 new aliases are set :

`@themePath` : Base directory of the current theme. This is not set if no theme is set.

And 4 that are not used by the system, but could be useful if you're using a tool (such as webpack, gulp etc) to build your assets :

`@themesWebPath` : Web directory for themes, equivalent to `@root/web/themes` (In 3.1.0 this `themes` is taken from the settings)  
`@themesWeb` : Web url for themes, equivalent to `@web/themes` (In 3.1.0 this `themes` is taken from the settings)  
`@themeWebPath` : Web directory for current theme. This is not set if no theme is set.  
`@themeWeb` : Web url for the current theme. This is not set if no theme is set.

## Caching

### Displayer cache (Pro)

Displayers are cached with the service `DisplayerCacheService`, .  
The caching parameters are controlled by the content block caching strategy. That strategy can define duration and different caching keys depending on user authentication, url and others.

Cache is enabled by default when devMode is disabled, this be changed by creating the `config/themes.php` file :

```
<?php 

return [
    'displayerCache' => false
];
```

Displayer caching use Craft internal caching dependencies, saving an entry for example will clear all the displayer caches that use this entry.

If something changes in your code (templates, theme preferences class, render events) and you're pushing to a production environment, clear the caches : `./craft invalidate-tags/themes::displayers`.

Field displayers are cached in the template `fields/_field` with the token `{% fielddisplayercache %}`, if you override a field template that does not extend this template, you would need to add that token or caching will be skipped.  
Same idea for file displayers which use the token `{% filedisplayercache %}`.

Each displayer method `beforeRender()` will be called, even for cached displayers, that can be used if you need to register asset bundles or other things.

The cache can be disabled at field or displayer level by overriding the `FieldInterface::getCanBeCached(): bool` method. Cache is currently disabled on :
- <del>MatrixField : Cache happens at the Matrix level</del> (Field removed in 3.1.0)
- TableField : Cache happens at the Table level
- FileFile and AssetRenderFile : Cache happens at file displayer level

Generally, any displayer that handle Assets (file displayers) should have its cache disabled, it's the file displayer themselves who should be responsible for caching. Caching such a field displayer will result in the `beforeRender` of file displayers to not be called.

### Rules cache  (Pro)

Theme resolution rules will be cached by default on environments where devMode is disabled, this can be changed by creating the `config/themes.php` file :

```
<?php 

return [
    'rulesCache' => false
];
```
If you change rules and deploy to a production environment, clear the cache : `./craft invalidate-tags/themes::rules`.

### Template cache

Template resolution will be cached by default on environments where devMode is disabled, this can be changed by creating the `config/themes.php` file :

```
<?php 

return [
    'templateCache' => false
];
```
If you create new templates and deploy to a production environment, clear the cache : `./craft invalidate-tags/themes::templates`

### Block cache

Block cache will be enabled by default on environments where devMode is disabled, this can be changed by creating the `config/themes.php` file :

```
<?php 

return [
    'blockCache' => false
];
```

Each block can have a cache strategy that defines how it will be cached. Add new strategies by responding to the event :

```
Event::on(BlockCacheService::class, BlockCacheService::REGISTER_STRATEGIES, function (RegisterBlockCacheStrategies $event) {
    $event->add(new MyCacheStrategy);
});
```
Strategy classes must implement `BlockCacheStrategyInterface` and their options extend `BlockStrategyOptions` which is a [configurable options](#configurable-options) class (but is not modifiable through events).

Each block can disable caching entirely by overriding the method `getCanBeCached(): bool`. The content block is non cacheable, but still has a caching strategy which will define displayers caching.

Block cache can be clear with the following command : `./craft invalidate-tags/themes::blocks`

## Scss compiling

Your themes can, if you need to, compile scss files into css. The compiler itself has its own [package](https://github.com/ryssbowh/scss-php-compiler), please refer to it for documentation.

:warning: All scss features are considered unstable until the underlying compiler has a stable release. It's likely future versions of this package will see breaking changes regarding scss compiling.

The default compiler defines the following :
- minified css on production
- sourcemaps disabled on production
- parent themes added as import paths. This means you can import scss files from a parent theme.
- Theme file loader plugin for images and fonts. This means you can reference assets (in the `url()` function) from a parent theme and they will be extracted.
- JSON Manifest plugin
- Public path set to `@themesWebPath/theme-handle` which is equivalent to `@webroot/themes/theme-handle`. That's where the css files will be written

You can overridde your theme's method `getScssCompilerOptions()` to change the default options, or `getScssCompilerPlugins()` to change the default plugins.

Compiling can be done in two ways :

### Scss bundle

Define a bundle that extends `Ryssbowh\CraftThemes\scss\ScssAssetBundle` and reference some scss files to compile. The compiling by default will only happen if devMode is on (This can be changed in the bundle). If you're on devMode and use such a bundle, the scss will be compiled at each request.

Example for a compilation that uses a manifest :
```
use Ryssbowh\CraftThemes\scss\ScssAssetBundle;

class FrontCssAssets extends ScssAssetBundle
{
    public $baseUrl = '/themes/my-theme';

    public $theme = 'my-theme';

    public $scssFiles = [
        'assets/src/scss/app.scss' => 'app.css'
    ];

    public $basePath = '@themeWebPath';

    //optional
    public $compilerOptions = [
        'style' => 'compressed'
    ];

    /**
     * Optional, only needed if you use a manifest
     */
    public function registerAssetFiles($view)
    {
        $manifestFile = \Craft::getAlias('@themeWebPath/manifest.json');
        if (file_exists($manifestFile)) {
            $manifest = json_decode(file_get_contents($manifestFile), true);
            $this->css[] = $manifest['app.css'];
        }
        parent::registerAssetFiles($view);
    }

    /**
     * Enable/disable compilation here
     */
    protected function isCompilingEnabled(): bool
    {
        return parent::isCompilingEnabled();
    }

    /**
     * Optionally change the compiler, the default one (defined by your theme) will be used otherwise
     */
    protected function getCompiler(): Compiler
    {
        return parent::getCompiler();
    }
}
```

### In templates

### Raw scss

Use the twig tag `scss` to compile scss at page load.

Example :
```
{% scss %}
    @import "../../scss/main.scss";
    
    h1 a::after { 
      content: "";
      background: center/contain no-repeat url(../../assets/images/image.png);
    }
{% endscss %}
```
The scss will be compiled once (and every time the scss is changed) and put in cache so your page load is not slowed down.

Imports or urls path are relative to the folder where the template is.

Caches can be cleared using the backend or the command `craft clear-caches/themes-scss-cache`

### File

You can also compile an existing file :

```
{% scss file "../../assets/src/scss/components/main.scss" %}
```

### Options

Use the `force` option to force the compiling.

```
{% scss force %}
    @import "../../scss/main.scss";
    
    h1 a::after { 
      content: "";
      background: center/contain no-repeat url(../../assets/images/image.png);
    }
{% endscss %}

// Or

{% scss file "../../assets/src/scss/components/main.scss" force %}
```

Use the `with options {}` to override some compiler options :

```
{% scss with options {style: 'compressed'} %}
    @import "../../scss/main.scss";
    
    h1 a::after { 
      content: "";
      background: center/contain no-repeat url(../../assets/images/favicon.png);
    }
{% endscss %}

// Or

{% scss file "../../assets/src/scss/components/main.scss" with options {style: 'expanded'} %}
```

Note that changing the compiler options `publicFolder` and `fileName` will have no effect as they will be overridden.

### Command line

Use `craft themes/scss/compile theme-handle src-file dest-file` to compile a scss file.