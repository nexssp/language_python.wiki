Below code has been found here: [Blender stackexchange](https://blender.stackexchange.com/questions/44560/how-to-supress-bpy-render-messages-in-terminal-output)

```py
logfile = 'blender_render.log'
open(logfile, 'a').close()
old = os.dup(1)
sys.stdout.flush()
os.close(1)
os.open(logfile, os.O_WRONLY)

# Some program/outputs here like blender operations etc etc

# disable output redirection
NexssStdout = json.JSONEncoder().encode(parsedJson)
# os.close(1)
# os.dup(old)
# os.close(old)
```

Also this is possible

```py
sys.stdout = sys.stderr
```