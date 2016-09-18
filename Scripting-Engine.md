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
Adding new functions for scripts to call is currently a more in-depth process.

Currently, it's only language specific. To define the function:

```c++
// equivalent to: int _add_one(lua_State* state)
LUA_FUNCTION(_add_one)
{
    // define 'argc' as the number of args
    // and require at least one argument
    LUA_ARGS_MIN(argc, 1);
    
    // get the first arg off the stack as a number
    int n = lua_tonumber(state, 1);

    // push n+1 onto the stack
    lua_pushinteger(state, n+1);
    
    // returns the number of return values pushed to the stack
    return 1;
}
```

Finally, register your function:

```c++
lua_register(CLuaManager->GetState(), "add_one", _add_one);
```