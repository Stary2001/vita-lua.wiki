## `http.request(meth, url, post_data)`

Returns a result similar to a file handle.

Use it like this:
```lua
local status, req = http.request("GET", url) -- "GET" Request `url`

if status == nil then -- Request was not successful.
  error("HTTP error: " .. tostring(req)) -- Error out.
end

local content = req:read("*a") -- Content now contains the result of the request.
req:close() -- Clean up.
```

## `http.get(url)`

Alias to `http.request("GET", url)`.

## `http.post(url, post_data)`

Alias to `http.request("POST, url, post_data)`.