
## [Debugging Physics](http://www.gdcvault.com/play/1020065/Physics-for-Game-Programmers-Debugging)

- Use reflection to expose objects.
- Use serialisation, via reflection, to do remote debugging.
- Use clang API to retrieve reflection information, save in JSON, generate code via StringTemplate.

## [Robustification through introspection and analysis tools](http://www.gdcvault.com/play/1015586/)

- GCC-XML is slow and generates too much data to be useful.
- clang API much more efficient.
- Write scripting "bridge", instead of binding generation, which uses reflected information to translate argument.
  - This is similar to the initial version of Ponder, V1. All scripting objects were looked up dynamically in the reflection information and the parameters translated on the fly. In V2 we generate a binding as it is more efficient.

## [Game Engine Metadata Creation with Clang](http://www.myopictopics.com/?p=368)

## [Parsing C++ in Python with Clang](http://eli.thegreenplace.net/2011/07/03/parsing-c-in-python-with-clang/)

