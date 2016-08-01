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
FUI( 'example1', [[
  label #myLabel 'hello world'
]] )
```

### Custom font/color

The label font and color can be set using [FSS](FSS), for example:

```lua
FSS{
  [ '.largeBold' ] = {
    font  = 'default-large-bold' -- 18pt, bold
  },
  [ '.red' ] = {
    color = '#f00'
  },
  [ '.blueSmall' ] = {
    color = '#00f',
    font  = 'default-small' -- 12pt
  },
}

FUI( 'example2', [[
  label #lab1 'large, bold, red' .largeBold.red
  label #lab2 'normal, red'      .red
  label #lab3 'small, blue'      .blueSmall
]] )
```