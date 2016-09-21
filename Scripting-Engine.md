**Note**: Most of this might change.

## Getting Started

First of all, include the scripting manager.


```c++
#include "sdk2013ce/scriptmanager.h"
```

This exposes the `CScriptManager` static class, which you can use to connect with the scripting system.

### Adding Hooks
Hooks are global functions that get called by C++ code.

Calling hooks from your game code is very easy.
```c++
CScriptManager::Call("HookName");
```

### Autorun Scripts

Put any scripts you want be executed automatically when the engine is launched into `scripts/lua/init`.


### Adding Functions
```diff
--- REMOVED ---
```