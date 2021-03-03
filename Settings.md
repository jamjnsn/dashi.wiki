App settings are preferably managed by the UI, but `/config/settings.json` can, of course, be managed by hand if desired.

## Root

```
{
    ...
}
```

#### pageTitle
The page title. Useful if rebranding for personal use or when using as a New Tab page. Only applied at build time for now. *(Default: `Dashi`)*

## `theme` (object)
An object containing various theming options.

#### `accentColor` (hex code)
The main accent color featured on various UI elements. *(Default: `#1FBC9C`)*

#### `topbarHasBackground` (boolean)
Whether or not the top bar should use the accent color as a background. *(Default: `true`)*

## `modules` (array)

```
...
[
    {
        "id": "0",
        "type": "link-list",
        ...
    }
]
```

In the future, the intent is to allow a variety of "modules" for different types of content. For now, only link lists are implemented.

#### `id` (integer)
A **unique** identifier for this module. Required for the UI to work with the right modules.

#### `type` (string)
The type of module. Currently only supports `link-list`.

## Link List Module

```
...
[
    {
        "id": "0",
        "type": "link-list",
        ...
        "name": "Links",
        "icon": "link-2",
        "links": [
            ...
        ]
    }
]
```

#### `name` (string)
The name or title of the list/category.

#### `icon` (string)
The name of the icon to use in the heading for this link list (uses [Feather](https://feathericons.com/)).

#### `links` (array)
The link entries for this list.

## Link List - Link
```
...
{
    "id": "0",
    "name": "New link",
    "icon": "",
    "url": "#"
}
```

#### `id` (integer)
A **unique** identifier for this link. Required for the UI to work with the right link.

#### `name` (string)
Link name/title.

#### `icon` (string)
The filename (with extension) of the link icon, located relative to `/config/icons`. Will work with images including SVG.

#### `url` (string)
The URL for this link.
