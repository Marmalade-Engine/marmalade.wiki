# [DRAFT] Plugin API

Each API typically has its own structure. This can be accessed from the main EngineAPI structure, and is referenced by a
forward declaration in plugin.h.

This means it only has to be imported if that API is needed. Each API should also include an init() function for setting
the function registry.

## Initialisation

```c
struct EngineAPI {
    int (*GetVersion)();
    struct Logger (*GetLogger)();
    
    struct ProjectBrowserAPI *ProjectBrowserApi;
    // Other API structures...
};

typedef void (*PluginInitFunc)();
typedef void (*PluginMainFunc)(struct EngineAPI engineApi);
```

Inside plugin:

```c
#include <plugin.h>

PLUGIN_EXPORT void PluginMain(struct EngineAPI engineApi) {
    // Plugin code here
    struct ProjectBrowserAPI projectBrowserApi = engineApi.ProjectBrowserApi;
    projectBrowserApi.Init();
    projectBrowserApi.RegisterFileType(...);
    // Other API stuff
}
```

## Function Registries

To avoid having to link the engine at run time, the engine API provides a function pointer registry which can be
obtained at run-time.

Each API structure usually has its own function pointer registry, meaning they only have to be included if the API is
used by the plugin.

```c
struct ProjectBrowserFunctionRegistry {
    int (*MatchByExtension)(void *args);
    int (*DefaultRename)(void *item);
    // ... other project browser functions
};

struct ProjectBrowserAPI {
    void (*Init)();
    struct ProjectBrowserFunctionRegistry*(*GetRegistry)();
};
```
