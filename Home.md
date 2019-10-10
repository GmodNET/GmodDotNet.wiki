# Welcome to the GmodNET wiki!

This wiki will try to cover all topics needed for writing .NET modules/plugins for Garry's Mod using GmodNET.

## Core concepts
GmodNET modules are essentially .NET Core (currently version 3.0) class libraries which reference [GmodNET.API nuget package](https://www.nuget.org/packages/GmodNET.API/) as their dependency. Each module should contain one or more implementation of `GmodNET.API.IModule` interface. GmodNET will instantiate each class derived from `IModule` by calling its parameterless constructor.

At some moment GmodNET will call each module's `Load(ILua LuaInterface, Func<IntPtr, ILua> GetILuaFromLuaStatePointerMethod)` method. `LuaInterface` argument will receive an object which should be used to communicate with Garry's Mod. `ILua` interface exposes same functionality as Garry's Mod's native `ILuaBase`. In fact, all `ILua` implementations are just managed wrappers around `ILuaBase` pointer. `GetILuaFromLuaStatePointerMethod` is a delegate which can extract `ILua` instance from the native `lua_state` pointer. It is designed to be used in managed functions pushed as C-functions to provide local Lua stack.

All modules also must implement `unload()` method. When this method is called by runtime, module should cleanup after itself gracefully: unregister hooks, delete console commands, etc. Any reference to unloaded module may cause undefined behaviour.

Modules' binaries and their placement must satisfy the following convention: Module's main dll, its `%modules_name%.deps.json`, and all dependencies must be placed in `Garrys_mod_root_folder/garrysmod/lua/bin/Modules/%exact_name_of_your_module_without_dll%/` folder. For example, if your module is called `TestNETModule.dll` and it depends on `SomeLibrary.dll` then `TestNETModules.dll`, `TestNETModule.deps.json`, `GmodNET.API.dll` and `SomeLibrary.dll` must be in `garrysmod/lua/bin/Modules/TestNETModule/' folder. Missing dependencies or `deps.json`, wrong naming may lead to uncaught exception and process termination.

Your module can bring any (potentially NuGet) .NET Core or .NET Standard dependencies, but remember that in current implementation all dll files are stored in memory and you don't want to have hundreds of megabytes of assemblies in RAM. All modules are isolated from each other, so one shouldn't worry about cross-module conflicting assemblies.

On GmodNET initialization, all modules will be loaded automatically. One can also load them by using `gmod_net_load_all` and `gmod_net_load_all_cl` console commands and unload by calling `gmod_net_unload_all` and `gmod_net_unload_all_cl`. Modules also can be loaded (unloaded) by global lua function `gmod_net_load_all_function()` (`gmod_net_unload_all_function`). All modules support hot-reloading without need to quit game.

## Safety disclaimer
__REMEMBER!!!__ All GmodNET modules have full access to the .NET Core API (including calls to native libraries) and run with the same privileges as Garry's Mod process. GmodNET per se __DOES NOT__ provide any safety boundaries or sandboxing. So, __never run Garry's Mod as an administrator or root__ and __use only trusted .NET modules__!