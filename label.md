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
FUI( '#example1', [[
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
    color = '#f00' -- red
  },
  [ 'label' ] = {
    color = '#0f0' -- green
  },
  [ '#lab4' ] = {
    color = '#00f', -- blue
    font  = 'default-small' -- 12pt
  },
}

FUI( '#example2', [[
  label #lab1 'My styles make me large, bold and red!' .largeBold.red
  label #lab2 'My style makes red!' .red
  label #lab3 'Labels are green by default!'
  label #lab4 'My id makes me small and blue!'
  label #lab5 'I am uniquely black!' color=#000
]] )
```