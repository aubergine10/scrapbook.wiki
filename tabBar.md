## Overview

A `tabBar` is a container, similar to a flow, in which one or more [`tab`](tab) buttons can be placed; only one `tab` button can be selected at a time.

## Syntax

### `tabBar`

> **`tabBar #id >#idContainer .style`**  
>  
> Where:
> * `#id` (optional) - the id of the tab bar
> * `>#idContainer` (conditional) - `#id` of tab content _container_
> * `.style` (optional) - style sheet name

### `tab`

> **`tab #id >#idContent 'caption'|@icon =true .style`**  
>  
> Where:
> * `#id` (optional) - button id
> * `>#idContent` (conditional) - `#id` of tab content FUI
> * `'caption'` (conditional) - button text
> * `@icon` (conditional) - button icon
> * `=true` (optional) - default tab
> * `.style` (optional) - style sheet name

Notes:

* `>#idContent` is only required if you're defining a tabbed panel (it's not needed for toggle buttons)
* Use either `'caption'` or `@icon`, not both (if both specified, only `@icon` will be used)
* If `=true` is specified on more than one button, only the last button to specify it will be selected

## Examples

### Tabbed panel

To create a tabbed panel, the `tabBar` must specify a container target (usually a frame or flow), and each `tab` button must specify which content should go in the container when selected.

```lua
FUI( '#example1', [[
  tabBar #tabs >#container
    tab #tab1 'first'  >#content1 =true
    tab #tab2 'second' >#content2
  frame #container vertical
]])

FUI( '#content1', [[
  flow #content1
    label 'example content for tab 1`
]])

FUI( '#content2', [[
  flow #content2
    label 'example content for tab 2`
]])
```

In the example above, `#tab1` is selected by default, causing the `#content1` flow to appear in `#container`. If the user clicks `#tab2` (or it's selected programmatically) then `#content1` will be removed and `#content2` will take its place. 

### Toggle buttons

If no container is specified for the `tabBar`, the `tab` buttons within it will act like radio buttons.

```lua
FUI( '#example2', [[
  tabBar #radioBar
    tab #btn1 'first' =true
    tab #btn2 'second'
]])
```

In the example above, `#btn1` is selected by default. Selecting `#btn2` will deselect `#btn1`.