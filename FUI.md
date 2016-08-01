## Overview


## Markup language

UI chunks are primarily defined using multi-line string literals containing HAML-like content as follows:

```lua
FUI( 'exampleDialog', [[
  window 'hello world' #main.window
    label 'some static text' .bold
    check 'a checkbox' =true #opt1
    check 'another checkbox' =false #opt2
]])
```

Indentation 

## ksdfskf