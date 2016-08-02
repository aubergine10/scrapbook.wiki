## Overview

Display a progress bar, with optional captions.

## Syntax

> **`progress #id 'caption' =value percentage .style`**
>  
> Where:
> * `#id` (optional) - progress id
> * `'caption'` (optional) - caption text
> * `=value` (optional) - current value (`0..1`), defaults to `0`
> * `percentage` (optional) - if specified, show percentage as text after bar
> * `.style` (optional) - style sheet name

## Examples

### Basic progress bar, 50%

```lua
Design '#example1' [[
  progress #prog1 =0.5
]]
```

### Show percentage as text

```lua
Design '#example2' [[
  progress #prog2 =0.25 percentage
]]
```

### Add a caption

```lua
Design '#example3' [[
  progress #prog3 =0.25 'Workload:'
]]
```

### Change bar color

```lua
Styles {
  [ 'progress.redToGreen' ] {
    spectrum = [[
      < 0.2: #f00,
      < 0.5: #FFB45C,
      < 1.0: #DAFF52,
      = 1.0: #0f0,
    ]]
  }
}

Design '#example4' [[
  progress #prog4 =0.75 .redToGreen
]]
```
