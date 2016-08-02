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
FUI( '#example1', [[
  progress #prog1 =0.5
]] )
```

### Show percentage as text

```lua
FUI( '#example2', [[
  progress #prog1 =0.25 percentage
]] )
```

### Add a caption

```lua
FUI( '#example3', [[
  progress #prog1 =0.25 'Workload:'
]] )
```

### Change bar color

```lua
uhm...?
```
