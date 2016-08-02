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

### Basic progress bar, 10%

```lua
Design '@example1' [[
  progress #prog1 =0.10
]]

local dlg = Dialog 'Progress: 10%' '#example1'
```

### Show percentage as text

```lua
Design '@example2' [[
  progress #prog2 =0.20 percentage
]]

dlg.caption 'Progress: 20%'
dlg.content.append '#example2'
```

### Add a caption

```lua
Design '@example3' [[
  progress #prog3 =0.30 'Workload:'
]]

dlg.caption 'Progress: 30%'
dlg.content.append '#example3'
```

### Change bar color

```lua
-- in your style.lua prototype
Style {
  [ 'progress.redToGreen' ] {
    spectrum = [[
      < 0.2: #f00,
      < 0.5: #FFB45C,
      < 1.0: #DAFF52,
      = 1.0: #0f0,
    ]]
  }
}

-- in control.lua
Design '@example4' [[
  progress #low  =0.10 .redToGreen
  progress #med  =0.40 .redToGreen
  progress #high =0.90 .redToGreen
  progress #full =1.00 .redToGreen
]]

dlg.caption 'Progress: 100%'
dlg.content.append '#example4'
```

### Updating values

```lua
-- single value
Update dlg '#prog1 =1.00'

-- old school (but faster)
dlg.content['#prog2'].value = 0.66

-- multiple values
Update dlg [[
  #prog3 =0.33
  #low   =0.00
  #med   =0.33
  #high  =0.66
  #full  =1.00
]]
```