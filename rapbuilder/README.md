# RAP Builder Overview

The `relsvr-rap` CLI builds Relativity Application Package (RAP) files from your application schema, resource files, assemblies, and custom pages. As part of the build process, the CLI will also perform certain validation checks on the RAP, such as whether assemblies contained within the RAP reference the expected version of Relativity SDKs for a given Relativity Server release. Starting with Relativity Server 2026, RAPs that are uploaded to a Relativity Server will display a warning if they do not pass RAP Builder's validations, or were built without using RAP Builder.

## Prerequisites

Before running the build, ensure the following tools are installed and available on your `PATH`:

- **[.NET SDK](https://dotnet.microsoft.com/download)** — required to install as a dotnet tool

## Installation

1. Find and download the latest `rapbuilder` [release from GitHub](https://github.com/relativitydev/server-release/releases).
2. Extract the contents of the zip file somewhere on your local computer. Make note of the folder that contains the Relativity.Server.RAPTool.nupkg.
3. Install or update RAP Builder:
   - **For first-time installation**: Use the [`dotnet tool install` command](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-tool-install) with the folder from step 2 as a source. For example:
     ```
     dotnet tool install --global Relativity.Server.RAPTool --add-source C:\Downloads\RAPBuilder
     ```
   - **For updating an existing installation**: Use the `dotnet tool update` command instead:
     ```
     dotnet tool update --global Relativity.Server.RAPTool --add-source C:\Downloads\RAPBuilder
     ```
4. Verify that RAP Builder has been installed by running `relsvr-rap -v`. This command should print the version of RAP Builder.
5. To uninstall RAP Builder, run `dotnet tool uninstall --global Relativity.Server.RAPTool`

## Command Syntax

```text
relsvr-rap build --source <path> --input <file> --version <version> --relativity-server-release <year> [--warnings-as-errors <true|false>] [--log-file <path>] [--log-level <level>]
```

## Parameters

| Parameter | Short Form | Required | Type | Description |
|-----------|------------|----------|------|-------------|
| --source | -s |Yes | String | Repository root for the RAP build. Paths inside the input XML are resolved from this directory. |
| --input | -i | Yes | String | Path to the RAP build XML (for example, `DevelopmentScripts\build.xml`). Can be absolute or relative to --source. |
| --version | -v | Yes | String | RAP package version (for example, `1.0.0.0`). |
| --relativity-server-release | -r | Yes | Integer | Target Relativity Server release year (for example, `2024`, `2025`). |
| --warnings-as-errors | -w | No | Boolean | Treat warnings as build failures when set to `true`. |
| --log-file | -l | No | String | File path for build logs (for example, `Artifacts\Logs\rapbuild.log`). |
| --log-level | --ll | No | String | Logging verbosity. Typical values: `Debug`, `Information`, `Warning`, `Error`, `Fatal`. |

## Input Parameter
The `--input` parameter expects an XML file with a particular structure. An example of this file is provided below.

```xml
<BuildTools>
  <RAPBuilder>
    <Applications>
      <Application name="SampleRap">
        <Destination>Artifacts\SampleRap.rap</Destination>
        <ApplicationSchema>ApplicationsXML/application.xml</ApplicationSchema>

        <Assemblies>
          <Assembly>Source\SampleRap\bin\SampleRap.dll</Assembly>
        </Assemblies>

        <ResourceFiles />

        <CustomPages>
          <CustomPage guid="a412cfce-098d-4339-96ba-72933ac2e707">Source\SampleRap.CustomPage\SampleRap.CustomPage</CustomPage>
        </CustomPages>
      </Application>
    </Applications>
  </RAPBuilder>
</BuildTools>
```

### application.xml Alignment Requirements

The `application.xml` schema must stay aligned with `build.xml`.

- Assembly names in `application.xml` must match assemblies included in `build.xml`.
- Custom page GUIDs must match exactly between both files.
- The application name/version metadata should reflect the package you are building.

The easiest way to create `application.xml` is exporting the application schema from Relativity and then validating that it matches your build inputs.


## Common Errors and Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `relsvr-rap` is not recognized | Tool not installed or not on `PATH` | Install the tool and ensure your shell can resolve `relsvr-rap` |
| Source directory does not exist | Invalid `--source` path | Verify the path exists and is readable |
| Project input file does not exist | Invalid `--input` path | Ensure `DevelopmentScripts\build.xml` exists at the specified location |
| Assembly not found in schema | `build.xml` and `application.xml` are out of sync | Add/update the assembly entry in `application.xml` |
| Custom page GUID mismatch | GUID differs between files | Ensure the same GUID is used in both files |

## Further Reading

Any example Relativity Application Package that uses RAP Builder can be found [here](https://github.com/relativitydev/server-sample-rap).