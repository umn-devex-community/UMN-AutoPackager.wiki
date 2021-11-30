# Overview

This document will go over the process of creating a package.  It will also cover the standard files that are required.

# Table of Contents

- [Overview](#overview)
- [Table of Contents](#table-of-contents)
- [Required Files](#required-files)
  - [detectVersions.ps1](#detectversionsps1)
    - [Description](#description)
    - [Basic Code](#basic-code)
  - [{packagename}.json](#packagenamejson)
    - [Description](#description-1)
    - [Basic Code](#basic-code-1)
  - [packageApp.ps1](#packageappps1)
    - [Description](#description-2)
    - [Basic Code](#basic-code-2)
- [Optional Files](#optional-files)
  - [helpers\getVariables.ps1](#helpersgetvariablesps1)
    - [Description](#description-3)
    - [Basic Code](#basic-code-3)

# Required Files

## detectVersions.ps1

### Description

This is the file used to detect if the version of the package found online is newer than the current version.

### Basic Code

```powershell
param(
    [Parameter(Mandatory = $true)]
    $GlobalConfig,

    [Parameter(Mandatory = $true)]
    $PackageConfig,
)

# Code to get the current version

$CurrentVersion = $PackageConfig.CurrentVersion
$NewVersion = "The version detected online"

if (Compare-Version -ReferenceVersion $CurrentVersion -DifferenceVersion $NewVersion) {
    return [hashtable]@{
        update  = $true
        version = $NewVersion
    }
}
else {
    return [hashtable]@{
        update  = $false
        version = $null
    }
}
```

## {packagename}.json

### Description

**This file must be named the same as the directory containing it.**

This is the file that contains all the information required to properly build the package. 

### Basic Code

See the [Package Json Overview](#package-json-overview) for more information.

## packageApp.ps1

### Description

The packageApp.ps1 file will be executed if the package needs to be created and added to the targeted package deployment systems.

### Basic Code

This is the basic code required to have a package created when required.  Most/all packages will require additional code to properly create the package.

```powershell
param(
    $GlobalConfig,

    $PackageConfig,

    $SiteTarget
)

# Put any code required ahead of the package creation here.

Build-MEMCMPackage -GlobalConfig $GlobalConfig -PackageConfig $PackageConfig -SiteTarget $SiteTarget
```

# Optional Files

## helpers\getVariables.ps1

### Description

This file specifies what variables are going to be leveraged while packaging this application.

### Basic Code

```powershell
param($PackageConfig)

$PackageVariableTable = [hashtable]@{
    "{example}" = "example"
    "{example2}" = $PackageConfig.Publisher
}

$PackageVariableTable
```
