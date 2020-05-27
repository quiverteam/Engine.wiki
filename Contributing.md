# Ideas for commits and such

## Commits
Commits should be formatted like this:
```
[Project] Commit Message
```
So, for example:
```
[tier0] Remove old X360 code and disable Win32-only code.
```

## Issues
Issue titles should be formatted like this:
```
[Feature-branch] Issue Desc
```
Issues should also contain descriptive info about the issue.
If there's a number of things that should get done, use a checklist.
Once the issue is resolved, please write a description of what solved the issue.

## Code Style
- Do not use anything from C++14 or higher. The engine only builds with C++11.
- Do not bring your own memory allocator. Memory allocation functions are provided by tier0 and mixing them can result in heap corruption.
- Avoid memory leaks where possible. (This really should be common sense)
- Don't use the STL data structures, always use tier1 stuff
- Source is written with a "C with classes" sort of style, so don't be afraid to use C-isms like pointers, function pointers, variadic args, etc.
- Don't include headers from the STL or C standard library unless absolutely needed.
- As denoted everywhere, memdbgon.h NEEDS to be the last include in a source file. 