## Introduction

Symphony does not currently have an automated release system. Therefore a release checklist has been created in order to avoid mistakes while building a release.

## Checklist

1. Build the core framework:
  - [ ] Pull the latest symphony-core2 repository changes and ensure everything is up-to-date: `git pull; git submodule foreach git checkout master; git submodule foreach git pull; git status`
  - [ ] Open the Developer Command Prompt for VS2012 and change directory to the root symphony-core2 source directory containing the Build.proj file (i.e. src\symphony-core)
  - [ ] Clean and build the project (*replace SYMPHONY_VERSION with the next release version number*):
  `msbuild Build.proj /t:Clean,Build /p:Configuration=Release /p:Platform=x64 /p:SYMPHONY_VERSION=2.0.2.1`
  - [ ] Copy the necessary assemblies from bin/x64/Release to symphony-matlab2/lib/Core Framework:
    - HDF5.dll
    - hdf5_hldll.dll
    - hdf5dll.dll
    - HDF5DotNet.dll
    - HekaDAQInterface.dll
    - HekaIOBridge.dll
    - HekaNativeInterop.dll
    - log4net.dll
    - Symphony.Core.dll
    - Symphony.ExternalDevices.dll
    - Symphony.SimulationDAQController.dll
    - szip.dll
    - zlib.dll
2. Build the app package:
