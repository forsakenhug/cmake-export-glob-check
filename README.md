# CMake Export Glob Check

Check an installed package before publishing it. A generated export such as
`demo.cmake` can accidentally load `demo-config.cmake` again when CMake scans
`demo-*.cmake` for per-configuration import files.

```sh
python check_export_glob.py staging/lib/cmake/demo
```

Requires Python 3.9+ and no dependencies. Pass the directory that directly
contains the installed .cmake files. It reads files without running CMake or
evaluating package scripts. Exit 0 means no matching collision, 1 identifies
matching files, and 2 means the directory could not be checked or contained no
recognized generated export. It checks the standard lowercase -config.cmake
and -config-version.cmake suffixes; it is not a general CMake interpreter or
an audit of hand-written globs or platform-dependent case aliases.

## Diagnose and verify

Give the installed export a distinct FILE name such as demo-targets.cmake,
then update the package config's include to match. Check for downstream users
of the old filename before changing a package's public layout. Verify the
result using a clean prefix.

The bundled fixture models the directory layout in [Expat #1624](https://github.com/libexpat/libexpat/issues/1624)
using a synthetic interface target. It does not build or change Expat.
Run with CMake 3.23+ and Ninja:

```sh
cmake -G Ninja -S examples/producer -B .qa/bad-build -DEXPORT_BASENAME=expat
cmake --install .qa/bad-build --prefix .qa/bad-prefix
python check_export_glob.py .qa/bad-prefix/lib/cmake/expat
cmake -G Ninja -S examples/consumer -B .qa/bad-consumer -DCMAKE_PREFIX_PATH="$PWD/.qa/bad-prefix"
```

On Windows with CMake 4.5.1 the check exits 1 and the consumer sees two
configuration loads. Repeat with separate build, prefix and consumer
directories and -DEXPORT_BASENAME=expat-targets. The check exits 0, and the
consumer finds the imported target with one configuration load.

See [CMake install(EXPORT)](https://cmake.org/cmake/help/latest/command/install.html#export)
for the generated glob behavior. Run the checker tests with
`python -m unittest -v`.
