## Overview

Display a text label.

## Syntax

> **`label #id 'caption' .style`**  
>  
> Where:
> * `#id` (optional) - label id
> * `'caption'` (optional) - label caption
> * `.style` (optional) - style sheet name

## Examples

### Default font/color

```lua
Design '@example1' [[
  label #myLabel 'hello world'
]]
```

### Custom font/color

The label font and color can be set using [FSS](FSS), for example:

```lua
-- styles.lua
Styles {
  [ 'label.largeBold' ] = { font   = 'default-large-bold' };
  [ 'label.red'       ] = { color  = '#f00' };
  [ 'label.both'      ] = { import = {'label.largeBold','label.red'} };
} 

-- control.lua
Design '@example2' [[
  label 'My styles make me large and bold!' .largeBold
  label 'My style makes red!' .red
  label 'I am large, bold and red!' .both
]]
```