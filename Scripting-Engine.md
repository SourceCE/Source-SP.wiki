## Getting Started

```c++
#include "SourceCE/scripto.h"
```

### Adding Hooks
Hooks are global functions that get called by C++ code. First, register your hook:
```c++
g_scriptManager.AddHook("HookName");
```
Typically, it's good practice to do this all in one place, like `DLLInit`.

Calling hooks from your game code is very easy.
```c++
g_scriptManager.Call("HookName");
```

### Autorun Scripts



### Adding Functions

