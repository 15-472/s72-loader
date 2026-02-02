# s72 Loader, s72 format to C++ data

This loader parses s72 scene information into a C++ data structure that mirror the [s72 specification](https://github.com/15-472/s72). It uses [sejp](https://github.com/ixchow/sejp) to parse the JSON.

To use it in your project, copy `S72.*pp` and `sejp.*pp` into your project and add them to your build.

We provide example code that demonstrates the use of the loader:

```
$ node Maekfile.js
$ bin/print_scene --scene example_scene\example.s72 --print
```

## C++ Adaptation of S72

All s72 objects are loaded into an `ObjectType` structure and all `ObjectType`s have a `std::string name` used to reference it.

All similar objects are stored in an associated `std::unordered_map< std::string, ObjectType > objects`, sorted by name. With the exception of `scene` (exactly one scene) and `drivers` being a `std::vector< Driver >` (to allow applying drivers in file-order as per the spec).

Object references are stored as bare pointers (into the appropriate `std::unordered_map`). As such, copying an `S72` is not supported (would need to do lots of pointer fixup), but moving it is.

The types `Texture` and `DataFile` don't appear in the S72 specification but are implied by the use of texture and data file references.

We make use of `std::variant` for cases where the specification says "exactly one of...".

It should be straightforward to extend this code to handle custom properties you may wish to add to s72. Currently, unrecognized object types and properties result in warnings being printed but are not fatal to loading.

## Data and Texture File Loading

This code _does not_ handle loading texture or data files, but it does compute the correct (s72-file-relative) paths to load them from; see `DataFile::path` and `Texture::path`. It also unifies multiple references to the same file into the same object.

It would be reasonable to (e.g.) add extra data members to `DataFile` and `Texture` and load them at the end of `S72::load` just after the path computation code.
