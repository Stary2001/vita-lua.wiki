## `os.sleep(s)`

Sleeps for `s` seconds.

## `os.usleep(us)`

Sleeps for `us` milliseconds.

## `os.shellparse(text)`

Parses the string `text` in a shell-like manner, returning a table.

## `math.round(num, idp)`

Rounds number `num`.

## `string.lines(str)`

Splits the string `str` into a table seperated by splitting them by newlines.

## `string.lpad(str, len, chr)`

Pads the string `str` to the left by adding `chr` enough times to make the string be the length of `len`.

## `string.rpad(str, len, chr)`

Pads the string `str` to the right by adding `chr` enough times to make the string be the length of `len`.

## `table.find(t, val)`

Iterates through the table `t` and checks if a value matches `val`, if so, returns the key.

## `table.keys(t)`

Returns the keys of table `t` in a table.

## `table.iterate(t, f)`

Iterates over table `t` and calls function `f` with the key and value.

## `table.map(t, f)`

Maps each element of table `t` with the function `f`, which gets called with key and value.
The returned value is placed back in it's place.
It will return the resulting table.