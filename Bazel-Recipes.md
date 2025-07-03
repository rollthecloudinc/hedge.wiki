# Fix ESBuild

Must modify two things.

```
    generate_config_json = """{
        "exports_directories_only": %s,
        "generate_local_modules_build_files": %s,
        "included_files": %s,
        "links": %s,
        "package_json": "%s",
        "package_lock": "%s",
        "package_path": "%s",
        "rule_type": "%s",
        "strict_visibility": %s,
        "workspace": "%s",
        "workspace_rerooted_path": "%s"
    }""" % (
        "true" if repository_ctx.attr.exports_directories_only else "false",
        "true" if generate_local_modules_build_files else "false",
        str(repository_ctx.attr.included_files),
        str(validated_links),
        str(repository_ctx.path(repository_ctx.attr.package_json)),
        str(repository_ctx.path(lock_file)),
        repository_ctx.attr.package_path,
        rule_type,
        "true" if repository_ctx.attr.strict_visibility else "false",
        repository_ctx.attr.name,
        _WORKSPACE_REROOTED_PATH
    )
```

```
"""
Utility helper functions for the esbuild rule
"""

load("@build_bazel_rules_nodejs//third_party/github.com/bazelbuild/bazel-skylib:lib/paths.bzl", "paths")

TS_EXTENSIONS = ["ts", "tsx"]
JS_EXTENSIONS = ["js", "mjs"]
ALLOWED_EXTENSIONS = JS_EXTENSIONS + TS_EXTENSIONS

def strip_ext(f):
    "Strips the extension of a file."
    return f.short_path[:-len(f.extension) - 1]

def resolve_entry_point(f, inputs, srcs):
    """Find a corresponding javascript entrypoint for a provided file

    Args:
        f: The file where its basename is used to match the entrypoint
        inputs: The list of all inputs
        srcs: List of direct src files to check

    Returns:
        Returns the file that is the corresponding entrypoint
    """

    no_ext = strip_ext(f)

    # check for the ts file in srcs
    for i in srcs:
        if i.extension in TS_EXTENSIONS:
            if strip_ext(i) == no_ext:
                return i

    # check for a js files everywhere else
    for i in inputs:
        if i.extension in JS_EXTENSIONS:
            if strip_ext(i) == no_ext:
                return i

    fail("Could not find corresponding entry point for %s. Add the %s.js to your deps or %s.ts to your srcs" % (f.path, no_ext, no_ext))

def desugar_entry_point_names(entry_point, entry_points):
    """Users can specify entry_point (sugar) or entry_points (long form).

    This function allows our code to treat it like they always used the long form.

    It also validates that exactly one of these attributes should be specified.

    Args:
        entry_point: the simple argument for specifying a single entry
        entry_points: the long form argument for specifing one or more entry points

    Returns:
        the array of entry poitns
    """
    if entry_point and entry_points:
        fail("Cannot specify both entry_point and entry_points")
    if not entry_point and not entry_points:
        fail("One of entry_point or entry_points must be specified")
    if entry_point:
        return [entry_point]
    return entry_points

def filter_files(input, endings = ALLOWED_EXTENSIONS):
    """Filters a list of files for specific endings

    Args:
        input: The depset or list of files
        endings: The list of endings that should be filtered for

    Returns:
        Returns the filtered list of files
    """

    # Convert input into list regardles of being a depset or list
    input_list = input.to_list() if type(input) == "depset" else input
    filtered = []

    for file in input_list:
        for ending in endings:
            if file.path.endswith("." + ending):
                filtered.append(file)
                continue

    return filtered

def generate_path_mapping(package_name, path):
    """Generate a path alias mapping for a jsconfig.json

    For example: {"@my-alias/*": [ "path/to/my-alias/*" ]},

    Args:
        package_name: The module name
        path: The base path of the package
    """

    pkg = {}

    # entry for the barrel files favor mjs over normal as it results
    # in smaller bundles
    pkg[package_name] = [
        path + "/index.mjs",
        path,
    ]

    # A glob import for deep package imports
    pkg[package_name + "/*"] = [path + "/*"]

    return pkg

def write_jsconfig_file(ctx, path_alias_mappings):
    jsconfig = struct(
        compilerOptions = path_alias_mappings,
    )

    jsconfig_contents = """{
        "compilerOptions": %s
    }""" % (
        str(jsconfig.compilerOptions)
    )

    config_file = ctx.actions.declare_file("jsconfig.json")
    ctx.actions.write(
        output = config_file,
        content = jsconfig_contents,
    )
    return config_file
```