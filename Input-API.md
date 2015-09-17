## `input.peek(mode = "positive")`
A mode of "positive" means pressed buttons are true and un-pressed buttons are false. A mode of "negative" inverts this logic.

### `buttons`
```
buttons.select`
buttons.start
buttons.up
buttons.down
buttons.left
buttons.right
buttons.l_trigger
buttons.r_trigger
buttons.cross
buttons.circle
buttons.square
buttons.triangle
buttons.any
```

The 'buttons' table contains all of the button codes used with `input.is_pressed`, but they are also available as functions on the pad object returned from `input.peek`.
An example would be:
```lua
local p = input.peek()
if p:select() then
  ...
end
```
or 
```lua
if input.is_pressed(buttons.select) then
  ...
end
```