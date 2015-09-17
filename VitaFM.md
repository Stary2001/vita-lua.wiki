## What is it?
VitaFM is the filemanager that is bundeled with vita-lua by default.

It can be used to launch scripts and homebrew, view directories and files and more!
It is written entirely in Lua with expandability in mind.

You can expand it with scripts and tweak it to your liking with a config file.

## How do I use it?
Using VitaFM is pretty simple.

When you start it, you will see a listing of the current directory, it being displayed at the top of the screen.

You can navigate using the D-Pad and press `X` to select.
Hit ".." to go back a directory or just hit `Circle` to go back in any Menu.

If you hit `X` on a file, the default action will be executed. If there is none, VitaFM will ask.

You can also hit `Triangle` to always get asked how you would like to open the file/directory selected as. 

If you hit `Square`, the VitaFM Menu will appear. There you can select to run a Program/Script, exit VitaFM or go back.

## Config file
The config file is located at `cache0:/VitaDefilerClient/Documents/vitafm.cfg`.

A config example:
```ini
[filetypes]
*=ask %f %e

.txt=viewer %f
.log=viewer %f

.lua=lua %f

.png=imgview %f
.jpg=imgview %f
.jpeg=imgview %f
.bmp=imgview %f

.ttf=font %f

.zip=mount %F

.velf=uvloader %F

[mount]
cache0:/VitaDefilerClient/Documents/vita-lua-examples.zip
```

This config is pretty straight forward and easy to read and write.

The `filetypes` section defines the actions for a file extension.

The `mount` section contains a list of files to mount using physfs.

The example here mounts `cache0:/VitaDefilerClient/Documents/vita-lua-examples.zip`.

>Note: You can temporarily disable loading the config by holding the left or right trigger.

## Expanding
You can expand VitaFM with programs or scripts.
### Programs
A simple example:
```lua
-- Example: Loading a file, uppercaseing it and displaying it.
local args = {...}
local f = physfs.open(args[1]) -- Open the file passed in via the first argument
if f ~= nil then
  local data = f:read("*a") -- read all
  f:close() -- close filehandle
  local UPPERCASE_DATA = string.upper(data)
  ui.pager(UPPERCASE_DATA, string.upper("UPPERCASE RULES!")) -- Display uppercased file with the pager.
else
  error("File ''" .. file .. "' could not be opened.")
end
```

### Scripts
These behave just like commands, but you can chain them.
```sh
imgview /path/to/fancy/slide1.png
imgview /path/to/fancy/slide2.png
imgview /path/to/fancy/slide3.png
viewer /path/to/fancy/reasons_to_do_stuff.txt
imgview /path/to/fancy/thanks.png
```