This API closely mirrors the C API for libvita2d.

# Basic Drawing

### `vita2d.init()`
Starts vita2d. This is called automatically, but you can use it if you want.

### `vita2d.term()`
Stops vita2d. This is called automatically, but you can use it if you want.

### `vita2d.clear_screen()`
Clears the screen.

### `vita2d.set_clear_color(rgba)`
Sets clear color - rgba is a packed color in format 0xaarrggbb

### `vita2d.start_drawing()`
### `vita2d.stop_drawing()`
These control drawing. Call them around your drawing functions, or they won't work.

### `vita2d.swap_buffers()`
Swaps the front and back buffers to present your wonderful art to the screen. Ideally, call this before stop_drawing.

### `vita2d.draw_pixel(x, y, color)`
Draws a pixel at `x`, `y` with the specified (packed) `color`.

### `vita2d.draw_line(x0, y0, x1, y1, color)`
Draws a line between `x0`, `y0` and `x1`, `y1` with the specified (packed) `color`.

### `vita2d.draw_rectangle(x, y, w, h, color)`
Draws a rectangle at `x`, `y` with the specified (packed) `color` and width/height.

### `vita2d.draw_circle(x, y, radius, color)`
Draws a circle at `x`, `y` with the specified (packed) `color` and radius.

# Textures

### `texture = vita2d.create_empty_texture(width, height)`
Creates an empty texture, for use with `texture:data()`.

### `texture = vita2d.load_texture(path)`
Loads a texture from `path`: autodetects the image type (from extension) so you don't have to!

### `texture = vita2d.load_texture(data)`
Loads a texture from the string `data`, useful for use with http / files.

### `w = texture:width()`
### `h = texture:height()`
Gets the texture's width/height.

### `ptr = texture:data()`
Gets a pointer to the texture's data. Don't use this unless you know what you're doing with it!

### `texture:draw(x, y)`
### `texture:draw_rotate(x, y, rad)`
### `texture:draw_rotate_hotspot(x, y, rad, center_x, center_y)`
### `texture:draw_scale(x, y, x_scale, y_scale)`
### `texture:draw_part_scale(x, y, part_x, part_y, part_w, part_h, x_scale, y_scale)`
### `texture:draw_tint(x, y, color)`
### `texture:draw_tint_rotate(x, y, rad, color)`
### `texture:draw_tint_rotate_hotspot(x, y, rad, center_x, center_y, color)`
### `texture:draw_tint_scale(x, y, x_scale, y_scale, color)`
### `texture:draw_tint_part_scale(x, y, part_x, part_y, part_w, part_h, x_scale, y_scale, color)`

Lots of ways of drawing your textures.
The _tint versions tint the texture a certain color, so you can have a grayscale texture and make it lots of different colors! As before, colours are packed.

### `vita2d.free_texture(tex)`
Frees a texture, so its resources can be used again.

# Fonts

### `font = vita2d.load_font(path)`
Loads a TrueType font from `path`.

### `font = vita2d.load_font(data)`
Loads a  font from the string `data`, useful for use with http / files.

### `font:draw_text(x, y, color, size, text)`
Draws text.

### `w = font:text_width(size, text)`
### `h = font:text_height(size, text)`
### `w, h = font:text_size(size, text)`
Gets text size, good for laying things out.
