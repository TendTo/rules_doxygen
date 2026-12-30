# Graphiz path example

This is an example of how to use the `doxygen` alongside `graphviz` to generate inheritance diagrams for C++ classes.
By default, `doxygen` looks for the `dot` executable in the system path, meaning that a system installation of `graphviz` will work out of the box.
If you want to make the build fully hermetic, you can specify the path to the `dot` executable in the `doxygen` rule, making it point to a `dot` binary of your choosing.

```bash
bazel build //graphviz:doxygen
```

This example is disabled on Windows, since the `graphviz` module does not support it.

> [!WARNING]
> Bazel provides relative paths, and doxygen supports a relative `dot_path` only from version `1.19.0` onwards (see [doxygen#12368](https://github.com/doxygen/doxygen/issues/12368)).
> Even then, `1.19.0` only finds `dot` if the path is a single folder (e.g., `bin`), not a nested one like those produced by `$(execpath <label>)`.

## Custom dot binary

The `dot` binary will be made available to the rule automatically.
Remember to add the `have_dot = True` parameter, otherwise no graphs will be produced.

```bzl
load("@doxygen//:doxygen.bzl", "doxygen")

# Assuming the binary is located in the same folder

filegroup(
    name = "dot_executable",
    srcs = select(
        {
            "@platforms//os:linux": ["dot"],
            "@platforms//os:macos": ["dot"],
            "@platforms//os:windows": ["dot"],
        },
        "Unsupported platform",
    ),
)

# Ideally, instead of using a local filegroup, you would want and external module, like "@graphviz//:dot"

doxygen(
    name = "doxygen",
    srcs = glob([
        "*.h",
        "*.cpp",
    ]),
    dot_path = "$(execpath :dot_executable)",
    have_dot = True,
    project_name = "graphviz",
)
```
