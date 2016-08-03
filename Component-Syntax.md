

## Tokens

### Design ID

The ID of a Design, sometimes used to import a design in to a component within another design.

Syntax: `@designId`

Example:

```lua
Design '@yourDesignID' [[
  ... component definitions ...
]]
```

For an example of the design ID being used to import designs in to existing components, see the [tabs](tabBar) component documentation.

### Component Name

Optional [`.name`](http://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.name) of a component.

Syntax: `#someUniqueName`

> Note: On the actual [LuaGuiElement](http://lua-api.factorio.com/latest/LuaGuiElement.html), the `#` will be removed.

Example:

```lua
Design '@demo' [[
  button #myUniqueName123
]]
```

If not specified, an auto-generated name based on the _FUI_ component type (_not_ LuaGuiElement type) will be used, something like `#button-67346`.

### 

### Component Caption

Optional [`.caption`](http://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.caption) (localisation key) of a component.

Syntax: `'your.locale-key'`

> Note: Factorio GUI components use a [`LocalisedString` table](http://lua-api.factorio.com/latest/Concepts.html#LocalisedString), rather than a string. To keep FUI markup as simple as possible, the caption only defines the first element of the table - the locale key. If required, you can directly access the `LocalisedString` table (see below for details) to use the additional features.

**Basic localised text**

Let's set a locale key for a label component:

```lua
-- control.lua or gui.lua

Design '@demo' [[
  label #myUniqueID 'gui.some-tasks-complete'
]]
-- LocalisedString table is: { 'gui.some-tasks-complete' }
```

At this point, if the label is shown on-screen the player will see "gui.some-tasks-complete" ...because we've not defined the localisations yet! Let's fix that:

```lua
-- locale file (eg: yourModFolder/locale/en/en.cfg)
gui.some-tasks-complete=Some tasks completed
```

**Changing the locale key**

You can set the labels' locale key at any time. Here's the easiest way:

```lua
-- conrol.lua or gui.lua

Update '@demo' [[
  #myUniqueId 'gui.tasks-complete'
]]
-- LocalisedString table is: { 'gui.tasks-complete' }
```

We'd better add a translation for that key:

```lua
-- locale file (eg: yourModFolder/locale/en/en.cfg)
gui.some-tasks-complete=Some tasks completed
gui.tasks-complete=Tasks complete!
```

**Direct access to the `LocalisedString` table**

For more advanced operations, you'll need to directly access the `LocalisationString` table:

```lua
-- control.lua or gui.lua

-- get reference to your label object
local myLabel = Update '@demo' ['#myUniqueID']

-- the current LocalisedString is:
myLabel.caption --> { 'gui.tasks-complete' }
```

**Localised text with parameters**

Let's make the `gui.some-tasks-complete` locale translation more useful:

```lua
-- locale file (eg: yourModFolder/locale/en/en.cfg)
gui.some-tasks-complete=__1__ of __2__ tasks completed
--                        ↑        ↑
--                        parameters
```

The values for those parameters are defined in the `LocalisedString` table...

```lua
-- In the LocalisedString table:
-- * index 1 is the locale key (currently 'gui.tasks-complete')
-- * index 2 is parameter 1
-- * index 3 is parameter 2
-- * etc...

caption[1] = 'gui.some-tasks-complete' -- locale key
caption[2] = 3 --> parameter __1__
caption[3] = 5 --> parameter __2__

-- LocalisedString table is: { 'gui.some-tasks-complete', 3, 5 }
-- So the label caption will show as: '3 of 5 tasks completed'
```

You can update the parameters whenever necessary and the label caption will update accordingly.

**Un-localised text**

If you want to display text that isn't localised, set the locale key to an empty string, followed by the static value (where the first parameter would usually go):

```lua
-- static text?
myLabel.caption = { '', 'Some un-localised text' }

-- static number?
myLabel.caption = { '', 9000 }

-- update at any time :)
myLabel.caption[2] = 9001 --> it's over 9000!
```

### Component Sprite

Optional [`.sprite`](http://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.sprite) of a component.

Syntax: `!spritePath`

> Note: Rather than have a dedicated `sprite-button` element, FUI has a generic `button` component. If you specify a sprite, a `sprite-button` element is used, otherwise it a `button` element is used. In addition, FUI sometimes emulates sprite functionality with a style sheet; for example it might use a `frame` with a specific background image rather than a `sprite-button`.

Example:

```lua
-- Note: Don't put quotes around the sprite path
Design '@demo' [[
  button #myUniqueName123 !item/iron-plate
]]
```

### `>#id(s)`

