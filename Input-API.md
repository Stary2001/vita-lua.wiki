## `input.peek(mode)`
When `mode` is nil, it is assumed `"positive"`.

The returned table has functions in it:

Assuming the returned table is named `pad`...

### `pad:select()`

Returns `true` if any of the buttons pressed is the select button.

### `pad:start()`

Returns `true` if any of the buttons pressed is the start button.

### `pad:up()`

Returns `true` if any of the buttons pressed is the up button.

### `pad:down()`

Returns `true` if any of the buttons pressed is the down button.

### `pad:left()`

Returns `true` if any of the buttons pressed is the left button.

### `pad:right()`

Returns `true` if any of the buttons pressed is the right button.

### `pad:l_trigger()`

Returns `true` if any of the buttons pressed is the left trigger.

### `pad:r_trigger()`

Returns `true` if any of the buttons pressed is the right trigger.

### `pad:cross()`

Returns `true` if any of the buttons pressed is the cross button.

### `pad:circle()`

Returns `true` if any of the buttons pressed is the circle button.

### `pad:square()`

Returns `true` if any of the buttons pressed is the square button.

### `pad:triangle()`

Returns `true` if any of the buttons pressed is the triangle button.

### `pad:any()`

Returns `true` if any buttons are pressed.

## `input.is_pressed(button)`

Returns if `button` is pressed.

`button` is a specific value, check `Button Codes` for more information.
