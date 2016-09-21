Note: I haven't tested this code

```lua
local method = {
  true  = 'disconnect_neighbour',
  false = 'connect_neighbour'
}

local red                  , green
    = defines.wire_type.red, defines.wire_type.green

local function switch( state, proxy )
  local toggle = proxy[1][method[state]]
  local target = { target_entity = proxy[2] }

  target.wire = red
  toggle(target)

  target.wire = green
  toggle(target)
end


script.on_event( defines.events.on_tick, function(event)
  if event.tick %2 then
    for _, v in pairs(global.switches) do
      switch( v.switch.get_or_create_control_behavior().disabled, v.proxies )
    end
  end
end )
```