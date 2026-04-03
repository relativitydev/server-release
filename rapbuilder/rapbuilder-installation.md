# RAP Builder Installation
This document covers the basic steps to install the Relativity Server RAPBuilder. For more details about usage of and functionality provided by RAPBuilder see [this document](./rapbuilder-overview.md).

## Prerequisites

Before running the build, ensure the following tools are installed and available on your `PATH`:

- **[.NET SDK](https://dotnet.microsoft.com/download)** — required to install as a dotnet tool

## Installation

1. Find and download the latest `rapbuilder` [release from GitHub](https://github.com/relativitydev/server-release/releases).
2. Extract the contents of the zip file somewhere on your local computer. Make note of the folder that contains the Relativity.Server.RAPTool.nupkg.
3. If RAP Builder has not ever been installed, use the [`dotnet tool install` command](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-tool-install) to install Relativity.Server.RAPTool using the folder from step 2 as a source. For example, if you downloaded the Relativity.Server.RAPTool.nupkg file to C:\Downloads\RAPBuilder, run `dotnet tool install --global Relativity.Server.RAPTool --add-source C:\Downloads\RAPBuilder`. If RAPBuilder is already installed, then you should use the `dotnet tool update` command instead (e.g. `dotnet tool update --global Relativity.Server.RAPTool --add-source C:\Downloads\RAPBuilder`).
4. To verify that RAPBuilder has been installed, you can try running `relsvr-rap -v`. This command should print the version of RAPBuilder.
5. To uninstall RAPBuilder, run `dotnet tool uninstall --global Relativity.Server.RAPTool`