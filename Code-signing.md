This article will cover basics of code signing in GmodNET.

# Overview

Code signing is a process of assigning a digital signature to a file, which can be used to verify authorship and ensure that file wasn't modified or corrupted. GmodNET has built-in functionality to get modules' signatures and check them against public keys provided by server. Before loading module clientside, GmodNET will request public key for this module from game server, and if such key exists, GmodNET will verify module against received key.

You can use code signing to prevent clients from replacing your module with some cheat, etc.

GmodNET base itself (`gmcl_dotnet_[osname]64.dll` and `GmodNET.dll`) makes use of code signing. By default, client's bootstrap Lua script will calculate components' hash sum and send it together with signature file to server. Only if server's GmodNET runtime verifies this signature with local public key, GmodNET will be loaded on client. This feature is called Secure Mode.