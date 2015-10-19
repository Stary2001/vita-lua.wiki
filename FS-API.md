## `fs.list(path)`
## `physfs.list(path)`
Returns a table with the files contained in that directory.

## `fs.mkdir(path)`
## `physfs.mkdir(path)`
Creates a directory at `path`.

## `fs.rmdir(path)`
## `physfs.delete(path)`
Deletes the directory at `path`.

## `fs.is_dir(path)`
## `physfs.is_dir(path)`
Returns whether `path` is a dir or not.

## `fs.is_file(path)`
## `physfs.is_file(path)`
Returns whether `path` is a file or not.

## `fs.is_link(path)`
## `physfs.is_link(path)`
Returns whether `path` is a link to something or not.

## `fs.chdir(path)`
## `physfs.chdir(path)`
Changes the current directory to `path`.

## `fs.is_relative(path)`
## `physfs.is_relative(path)`
Returns whether `path` is a relative path or not.

# PhysFS Specific
## `physfs.mount(path, mountpoint, append = true)`
Mounts the file/directory specified by path into the PhysFS virtual filesystem at the specified mountpoint.