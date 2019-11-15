# Welcome to the GmodNET wiki!

This wiki will try to cover all topics needed for writing .NET modules/plugins for Garry's Mod using GmodNET.

## Core concepts
GmodNET modules are essentially .NET Core (currently version 3.0) class libraries which reference [GmodNET.API nuget package](https://www.nuget.org/packages/GmodNET.API/) as their dependency. Each module should contain one or more implementation of `GmodNET.API.IModule` interface. GmodNET will instantiate each class derived from `IModule` by calling its parameterless constructor.

At some moment GmodNET will call each module's 
```csharp
public void Load(ILua LuaInterface, bool is_serverside, GetILuaFromLuaStatePointer del, AssemblyLoadContext assembly_context)
```
method. `LuaInterface` parameter will receive an object which should be used to communicate with Garry's Mod. `ILua` interface exposes same functionality as Garry's Mod's native `ILuaBase`. In fact, all `ILua` implementations are just managed wrappers around `ILuaBase` native pointer. 

`del` is a delegate of type 
```csharp
public delegate ILua GetILuaFromLuaStatePointer(IntPtr lua_state_pointer);
```
which can extract `ILua` instance from the native `lua_state` pointer. It is designed to be used in managed functions pushed as C-functions to provide local Lua stack access.

Parameter `assembly_context` will recive an instance of [AssemblyLoadContext](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext) in which module was loaded. It is a good idea for module to listen to [AssemblyLoadContext.Unloading](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext.unloading) event and cleanup everything, which can prevent `AssemblyLoadContext` from unloading, like running threads, etc.

All modules also must implement
```csharp
public void Unload();
```
method. When this method is called by runtime, module should cleanup after itself gracefully: unregister hooks, delete console commands, etc. Any reference to unloaded module may cause undefined behaviour. Notice that this method won't be called when native Lua engine is about to shut down. To perform cleanup at this stage, listen to `assembly_context.Unloading` event as described above.

Modules' binaries and their placement must satisfy the following convention: Module's main dll, its `%modules_name%.deps.json`, and all dependencies must be placed in `Garrys_mod_root_folder/garrysmod/lua/bin/Modules/%exact_name_of_your_module_without_dll%/` folder. For example, if your module is called `TestNETModule.dll` and it depends on `SomeLibrary.dll` then `TestNETModules.dll`, `TestNETModule.deps.json`, `GmodNET.API.dll` and `SomeLibrary.dll` must be in `garrysmod/lua/bin/Modules/TestNETModule/` folder. Missing dependencies or `deps.json`, wrong naming may lead to uncaught exception and process termination. If you signed your module with [GmodNetModuleSigner](https://github.com/GlebChili/GmodNetModuleSigner), put corresponding `*.modulekey` and `*.modulesign` files in the same folder.

Your module can bring any (potentially NuGet) .NET Core or .NET Standard dependencies, together with native libraries.

On GmodNET initialization, all modules will be loaded automatically. One can also load them by using `gmod_net_load_all` and `gmod_net_load_all_cl` console commands and unload by calling `gmod_net_unload_all` and `gmod_net_unload_all_cl`. Modules also can be loaded (unloaded) by global lua function `gmod_net_load_all_function()` (`gmod_net_unload_all_function`). All modules support hot-reloading without need to quit game.

## Safety disclaimer
__REMEMBER!!!__ All GmodNET modules have full access to the .NET Core API (including calls to native libraries) and run with the same privileges as Garry's Mod process. GmodNET per se __DOES NOT__ provide any safety boundaries or sandboxing. So, __never run Garry's Mod as an administrator or root__ and __use only trusted .NET modules__!