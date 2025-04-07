# [DRAFT] Plugin API

Each API typically has its own structure. This can be accessed from the main EngineAPI structure, and is referenced by a
forward declaration in plugin.h.

This means it only has to be imported if that API is needed. Each API should also include an init() function for setting
the function registry.

There are two types of structures: Engine-provided and Plugin-provided.

- Engine-Provided: Function pointers are set by the engine and called by the plugin. e.g. EngineAPI, Function Registries
- Plugin-Provided: Function pointers are set by the plugin and called by the engine, e.g. FileRegistration

These are tagged with the ENGINE_PROVIDED and PLUGIN_PROVIDED macros respectively.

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

Function registries are typically used by internal functions, such as default implementations. In the example below, the
registry is used to provide the MatchByExtension and DefaultRename functions. MatchByExtension is used by the
MATCH_BY_EXTENSION helper macro, and isn't designed to be called directly by the user.

Other functions APIs provide are usually in the top-level API structure.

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

<details>

<summary>How this works internally</summary>

## Internals

Every API structure has an Impl class:

```c++
class EngineApiImpl {
    public:
        static int GetVersion();
        static void Print(char *str);
    };

    class ProjectBrowserApiImpl {
    public:
        static void Init();
        static struct ProjectBrowserFunctionRegistry *GetRegistry();

        static int MatchByExtension(void *args);
        static int DefaultRename(void *item);
    };
```

These function pointers are set by the engine:

```c++
void setup() {
    EngineAPI api{};
    api.GetVersion = &EngineApiImpl::GetVersion;

    static auto projectBrowserApi = ProjectBrowserAPI{
            .Init = &ProjectBrowserApiImpl::Init,
            .GetRegistry = &ProjectBrowserApiImpl::GetRegistry};
    api.ProjectBrowserApi = &projectBrowserApi;
}

int Marmalade::ProjectBrowserApiImpl::MatchByExtension(void* args) {
    LOG_INFO("MatchByExtension");
    return false;
}

int Marmalade::ProjectBrowserApiImpl::DefaultRename(void* item) {
    LOG_INFO("DefaultRename");
    return false;
}

void Marmalade::ProjectBrowserApiImpl::Init() {
    LOG_INFO("Project browser init");
}

struct ProjectBrowserFunctionRegistry* Marmalade::ProjectBrowserApiImpl::GetRegistry() {
    static auto funcs = ProjectBrowserFunctionRegistry{
            .MatchByExtension = &ProjectBrowserApiImpl::MatchByExtension,
            .DefaultRename = &ProjectBrowserApiImpl::DefaultRename
    };
    return &funcs;
}
```

</details>

## APIs

- [ProjectBrowser]([DRAFT]-Project-Browser)
- [Communication]([DRAFT]-Communication-API)
- Preferences
- ProjectManagement
- GraphicsLibrary
- AudioLibrary
- FileManagement
- [Licensing]([DRAFT]-Licensing)
