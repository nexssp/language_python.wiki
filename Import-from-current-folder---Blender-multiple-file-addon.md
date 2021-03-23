## Import from current folder / Blender multiple file addon

This is very handy if you use multiple files when creating addon for Blender.
Blender's addon files `cwd - current working directory` is not in the addon's folders when script is running.  

Use `.` after `from` command.

```py
from . filename import function, var
```