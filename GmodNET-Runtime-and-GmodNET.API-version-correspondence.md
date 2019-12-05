# GmodNET and GmodNET.API

For the sake of convenience GmodNET Runtime and Module API are separate packages. Module developers should reference [GmodNET.API NuGet package](https://www.nuget.org/packages/GmodNET.API/) and not GmodNET Runtime. GmodNET.API will change much less frequently than GmodNET Runtime, so compiled modules will run on different runtime versions. To understand what version of GmodNET.API to reference see version [correspondence matrix](https://github.com/GlebChili/GmodDotNet/wiki/GmodNET-Runtime-and-GmodNET.API-version-correspondence#gmodnet-and-gmodnetapi) below. Note that different versions of runtime may register different lua functions and console commands, but for the most usage scenarios this should be a non-issue.

# Version correspondence
| GmodNET Runtime | GmodNET.API |
|-----------------|-------------|
|[v 0.5.0 Buzuluk](https://github.com/GlebChili/GmodDotNet/releases/tag/0.5.0-alpha) | [v 0.5.0](https://www.nuget.org/packages/GmodNET.API/0.5.0) [![NuGet](https://img.shields.io/badge/nuget-v0.5.0-blue)](https://www.nuget.org/packages/GmodNET.API/0.5.0)|
|[v 0.4.2 Nakhodka](https://github.com/GlebChili/GmodDotNet/releases/tag/0.4.2-alpha) | [v 0.4.1](https://www.nuget.org/packages/GmodNET.API/0.4.1) [![NuGet](https://img.shields.io/badge/nuget-v0.4.1-blue)](https://www.nuget.org/packages/GmodNET.API/0.4.1)|
|[v 0.4.1 Nakhodka](https://github.com/GlebChili/GmodDotNet/releases/tag/0.4.1-alpha) | [v 0.4.1](https://www.nuget.org/packages/GmodNET.API/0.4.1) [![NuGet](https://img.shields.io/badge/nuget-v0.4.1-blue)](https://www.nuget.org/packages/GmodNET.API/0.4.1)|
|[v 0.3.1 Belgorod](https://github.com/GlebChili/GmodDotNet/releases/tag/v0.3.1-alpha) | [v 0.3.1](https://www.nuget.org/packages/GmodNET.API/0.3.1) [![NuGet](https://img.shields.io/badge/nuget-v0.3.1-blue)](https://www.nuget.org/packages/GmodNET.API/0.3.1)|