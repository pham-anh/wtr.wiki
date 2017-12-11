# In Windows, DOS
When a command is issued, it will be search in
1. Current working directory (`pwd`)
2. The directories declared in `$PATH` of the current user


# In LINUX
When a command is issued, it will be search in
* The directories declared in `$PATH` of the current user ONLY

If the command is not in the `$PATH`, then we can type absolute path or relative path to that command to run it.

## Update `$PATH`, appending a directory

```shell
> PATH = $PATH: /the/dir/to/append # note that `PATH =`, not having `$` sign before it
```