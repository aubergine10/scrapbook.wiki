## Overview

Display a text label.

## Syntax

> **`label #id 'caption' .style`**  
>  
> Where:
> * `#id` (optional) - label id
> * `'caption'` (optional) - label caption
> * `.style` (optional) - style sheet name

## Example

```lua
FUI( 'example1', [[
  label #myLabel 'hello world'
]] )
```

## Notes

The label font and color can be set using [FSS](FSS).