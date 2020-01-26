## Python 3

```py
NexssStdout = json.dumps(parsedJson, ensure_ascii=False).encode('utf8','surrogateescape')
# STDOUT
print(NexssStdout.decode('utf8','surrogateescape'))

```
## Python 2

```py
reload(sys)
sys.setdefaultencoding('utf8')

parsedJson["test"] = "test"

NexssStdout = json.dumps(parsedJson, ensure_ascii=False)

print(NexssStdout)
```