# PHONY target
These are targets that don't correspond to built files. They are used just to run arbitrary commands (that don't fit well into the build-a-file mentality). The following executes `dir` when someone specifies the target `show_dir`. `"dir"` could be replaced with a real python function
```
env.AlwaysBuild(env.Alias("show_dir", action="dir"))
```

# Loading dependencies from a JSON file
This is a way to store you dependencies in a simple data structure and loaded programmatically in your `SConstruct`

You can save the following to a file, e.g., `deps.json`
```Python
[["a.do", ["i1", "i2"], ["o1", "o2"]], ["b.do", ["i3"], ["o4"]]]
```

Then in your `SConstruct` you can do this:
```Python
def deps_from_json(fname):
    import json
    with open(fname, "r") as fhandle:
        return json.load(fhandle)

# dep_list = deps_from_json("deps.json")
#Generate builder instances from list
for do_file, inputs, outputs from dep_list:
    env.StataBuild(target = outputs, source = do_file, depends=inputs)
```

# ...