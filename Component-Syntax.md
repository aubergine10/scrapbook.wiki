

## Tokens

### ID

ID of a GUI component within a Design.

Syntax: `#id`

* 0 or 1 per definition

### 

### Caption

Caption (localisation string) of a component.

Syntax: `'caption'`

> Note: Factorio GUI components always require a [`LocalisedString` table](http://lua-api.factorio.com/latest/Concepts.html#LocalisedString) for on-screen text. To keep FUI markup as simple as possible, the caption token only defines the first element of the table - the locale string. If required, you can directly access the `LocalisedString` table (see below for details) to access additional features.

For example, let's set a basic locale caption for a label component:

```lua
-- label definition in control.lua or gui.lua
Design '@demo' [[
  label #myUniqueID 'gui.tasks-complete'
]]
```

The `LocalisedString` table for the label will be `{ 'gui.tasks-complete' }`. Next, you'll need to specify the text for that locale string in your locale files, for example:

```lua
-- in your locale file (eg: yourModFolder/locale/en/en.cfg)
gui.tasks-complete=Some tasks completed
```

But what if you want to tell the user how many tasks have actually been completed? To do that, start by adding parameter markers in the locale file (see [`LocalisedString` docs](http://lua-api.factorio.com/latest/Concepts.html#LocalisedString) for more info):

```lua
-- in your locale file (eg: yourModFolder/locale/en/en.cfg)
gui.tasks-complete=__1__ of __2__ tasks completed
```

To set the values of the parameters, you'll need a direct reference to the label's `caption` table:

```lua
-- get reference to your label object
local myLabel = (Update '@demo')['myUniqueID']

-- the current caption is:
myLabel.caption --> { 'gui.tasks-complete' }
```

Now you can set the required parameters:

```lua
-- in the caption table:
-- * index 1 is the locale string ('gui.tasks-complete')
-- * so, index 2 is parameter 1, index 3 is parameter 2, etc.

caption[2] = 3 --> parameter __1__
caption[3] = 5 --> parameter __2__

-- caption object is now: { 'gui.tasks-complete', 3, 5 }
-- your label will display: '3 of 5 tasks completed'
```

But what if you want to just display some static, un-localised text? Simply set the caption table with an empty string as its first value:

```lua
myLabel.caption = { '', 'Some static, un-localised text' }
```

### Icon

Icon (image) to display on a component.

Syntax: `!icon`

### `@idImport`

### `>#id(s)`

