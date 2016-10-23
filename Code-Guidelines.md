These code guidelines are not enforced, but they are here to keep the project neat.

## Directories
Any third-party code goes in `src/thirdparty/`, and libs can then be copied over to `src/lib/public/`.

If you are creating a new DLL or other core project component, you may create a new folder in `src/` or `src/utils/`, depending on the scale of your component. Try to add new functionality to already existing components first.
