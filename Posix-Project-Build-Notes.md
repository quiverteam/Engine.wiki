# Posix Project Build Notes
These are notes for posix-support projects

# inputsystem
#### Dependencies
- SDL2
- tier4

***

#### Description of Changes
Rewrote inputsystem with SDL2 for both Windows and Linux.

Previously used Win32 API and DInput.

***

#### Notes
- `USE_OLD_INPUTSYSTEM` disables the new stuff

***

# tier0
#### Dependencies
- None

***

#### Description of Changes
Added an abstraction layer for Linux.

***

#### Notes
- Some functions (especially performance counting ones) implemented as stubs for now.

***

# tier1

#### Dependencies
- None

***

#### Description of Changes
No Changes.

***

#### Notes
None
***
