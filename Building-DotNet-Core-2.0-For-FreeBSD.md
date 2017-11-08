## Disclaimer

Support for FreeBSD is in early stages.
Instructions bellow may or may not give you what you want. 
Get ready for bumpy road.
You have been warned!
Tested only on basic FreeBSD 11.0 image.

## Overview

### Runtime vs. Software Development Kit (SDK)

In general, there are two products - Runtime and SDK. The Runtime (among other functions), converts the Intermediary Language code (IL) to runnable binaries that are executed on the target system. The SDK consists of the base components that are used by developers to write software. 

There are two parts to each product: Platform specific code, and "managed" dotnet components. The platform specific code is built using autogen, cmake (and some python) and compiled against standard C libraries with standard C/C++ compilers (GCC, Clang, musl). The managed dotnet components, however, are built using managed tools written in C# against DotNet. On Windows, this is supported by the .Net Framework and Visual Studio. On Linux, this is supported by DotNetCore 1.0. As FreeBSD does not (fully) support either, we have the following choices:
- Import the managed components in binary format from another platform
- Build the components with Mono

This instruction set focuses on the former. 

### Repositories

There is no single git Repository that represents the entire dotnet core build. It is very difficult at this point to get all the parts glued together. This cohesion will be needed at some point for adding package to ports collection, but is not currently in scope for these instructions. [Source-build](https://github.com/dotnet/source-build) project is trying to make build easier and support OS vendors. 

If you are looking for bleeding edge code, please use the freebsd branch from [wfurt/coreclr](https://github.com/wfurt/coreclr), [wfurt/corefx](https://github.com/wfurt/corefx) and [wfurt/core-setup](https://github.com/wfurt/core-setup).

### Building .NET repos

In a simplified way, the build dependencies are cli->core-setup->corefx->coreclr. The Command Line Interface (cli) needs a number of components like msbuild and the Roslyn compiler. We willwill attempt to build all the repos in reverse order, starting with the coreclr. Most repos build debug version by default which one can override by appending  -release or the release keyword to various build instructions.

### Updates

* 10/04/17: tw- merges done for coreclr and core-setp. Simplified instructions for coreclr, syntax change for osgroup
* 11/08/17: re-org. Added Windows build links

## Building coreclr

First of all, one needs usual .NET build dependencies. 

`pkg install cmake git llvm39 icu libunwind bash python2 krb5`

The build system expects all the clang/llvm tools to exist with version number. The default 3.8 should be sufficient but it was difficult to use with current build system. 

To build FreeBSD native parts of coreclr run:

`./build.sh -clang3.9 -release`


### Building Corelib

Second part of coreclr is corelib. That part is managed code and it expects functional SDK.
This is normally solved by using older version for build (does not exist yet for FreeBSD).
Long run this can be done by mono or via some other means. For now, we will use Linux to do managed parts of the build. Original documentation for [1.x](https://github.com/dotnet/coreclr/blob/master/Documentation/building/freebsd-instructions.md) used Windows. 
It is **mandatory** that managed part needs to be built from same branch and/or commit hash.
Also debug/release flavors are not binary compatible. Managed and native part needs to either be both release or both debug.  

### Building corelib on Windows 

The entire coreclr can be built on Windows by following these instructions:

https://github.com/dotnet/coreclr/blob/master/Documentation/building/windows-instructions.md

Runtime allows to run C# assemblies on FreeBSD. SDK allows to develop and build assemblies on FreeBSD.
End goal is to support both for right now the focus is on getting runtime working properly.

### Building corelib on Linux

There are two caveats (aside from inconvenience) we need to overcome with Linux build. 

Linux (and other platform) assemblies can be "crossgen"ed. That is optimization which would put in native code for given platform. 

```
Unhandled Exception: System.BadImageFormatException: Could not load file or assembly 'System.Runtime, Version=4.2.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'. An attempt was made to load a program with an incorrect format.```

You can use 'file' utility to get basic info about assembly:

```file foo.dll

System.Private.CoreLib.dll: PE32+ executable (DLL) (console) x86-64 Mono/.Net assembly, for MS Windows
vs
file foo.dll: PE32 executable (DLL) (console) Intel 80386 Mono/.Net assembly, for MS Windows
```
Current branches has `-skipcrossgen` option.

Alternativaly one can use `export COMPlus_ZapDisable=1` environmental variable to tell runtime to ignore native code in assemblies. 


#### When doing "normal" build on Linux, corelib would get some features available only on Linux.
That may not matter for simple "Hello World" but it will cause troubles.
Easiest way is to edit `clr.coreclr.props`

```
@@ -34,7 +34,7 @@
   </PropertyGroup>

   <PropertyGroup Condition="'$(TargetsLinux)' == 'true'">
-    <FeatureManagedEtw>true</FeatureManagedEtw>
-    <FeaturePerfTracing>true</FeaturePerfTracing>
+    <FeatureManagedEtw>false</FeatureManagedEtw>
+    <FeaturePerfTracing>false</FeaturePerfTracing>
   </PropertyGroup>
 </Project>
```
Long term goal would be to allow cross-platform build. There may be fragments in place but it will need more exploration and testing. Windows build.cmd has 'freebsdmscorlib' option and that can be ported to NIX branches. 


With that we can run Linux build:
```
./build.sh -clang3.9 -skipcrossgen -release
```
That will produce `bin/Product/Linux.x64.Release/System.Private.CoreLib.dll`

Copy that to FreeBSD system to `bin/Product/FreeBSD.x64.Release` directory.
To make debug easier copy also `bin/Product/Linux.x64.Release/PDB/System.Private.CoreLib.pdb` to same location.
That will be handy for analyzing stack traces. 

## Verification and testing
If everything is OK, one should be able to run simple assembly on FreeSBD now.

To run PAL tests do from coreclr root:
```
./src/pal/tests/palsuite/runpaltests.sh $PWD/bin/obj/FreeBSD.x64.Debug $PWD/bin/paltestout
```
It is important to use absolute path for the parameters e.g. ./bin/XX does not work

To build managed tests we will again need OS capable of producing managed assemblies.
On Linux one can run
```
./build-test.sh debug
```
and that will create test assemblies. This step will take LONG time and it will needed resources. 
It was failing on 2 core systems with 2G of RAM. 4G seems ok. It should finish with something like:
```
Command execution succeeded.
Command successfully completed.
Test build successful.
Test binaries are available at /home/furt/git/wfurt-coreclr/bin/tests/Linux.x64.Release
To run all tests use 'tests/runtests.sh' where:
    testRootDir      = /home/furt/git/wfurt-coreclr/bin/tests/Linux.x64.Release
    coreClrBinDir    = /home/furt/git/wfurt-coreclr/bin/Product/Linux.x64.Release
    coreFxBinDir     = /home/furt/git/wfurt-coreclr/bin/tests/Linux.x64.Release/Tests/Core_Root
    testNativeBinDir = /home/furt/git/wfurt-coreclr/bin/obj/Linux.x64.Release/tests
```



## Building CoreFX
CoreFX provides set of libraries providing compliance with .net standard - 2.0 in current state. 
That is essentially needed to run any decent application. The challenges here are similar to challenges to building coreCLR. However build of corefx has some preliminary support for cross-targeting platforms. 
Some managed code in CoreFX has OS specific implementations and we need to pick proper one to run properly on FreeBSD. 

### Building managed components on Windows
To build the manage components in Windows please follow the instructions here:
Framework (corefx):
https://github.com/dotnet/corefx/blob/master/Documentation/building/windows-instructions.md

### Building managed components on GNU/Linux
To build managed parts on GNU/Linux
: 
```
./build.sh -OS=FreeBSD -buildtests -skiptests -SkipManagedPackageBuild [-release]
```
This will produce assemblies under `bin/*`. `-buildtests` can be omitted if there is no intention to execute test on FreeBSD. Copy everything from `bin/*` to your FreeBSD system.

Just to be sure, remove any possible Linux binaries. 
```
rm -rf bin/obj/FreeBSD.x64.Debug bin/FreeBSD.x64.Debug/native
```
Cmake may get confused is it sees old artifacts. 

To Build native parts on FreeBSD
```
./src/Native/build-native.sh -clang3.9 -release
```

#### Testing
Steps bellow need changes from wfurt/corefx. Pull from there or get patches. 
For now, there are some unusual steps. The copy instructions assume core-setup, corefx and coreclr are in same diectory next to each other. 

##### core-setup

```
cd core-setup
mkdir -p  bin/obj
echo 'static char sccsid[] __attribute__((used)) = "stub";' > bin/obj/version.cpp
sed -I old  's@../../../version.cpp@bin/obj/version.cpp@' src/corehost/CMakeLists.txt
src/corehost/build.sh --arch x64 --hostver "2.0.0" --apphostver "2.0.0" --fxrver "2.0.0" --policyver "2.0.0" --commithash `git rev-parse HEAD`
```
This will produce native FreeBSD dotnet binary, libhostfxr.so and libhostpolicy

With that, go back to corefx tree:
```
cp ../core-setup/cli/exe/dotnet/dotnet bin/testhost/netcoreapp-FreeBSD-Debug-x64/dotnet
cp ../core-setup/cli/fxr/libhostfxr.so bin/testhost/netcoreapp-FreeBSD-Debug-x64/host/fxr/9.9.9/libhostfxr.so
cp ../core-setup/cli/dll/libhostpolicy.so bin/testhost/netcoreapp-FreeBSD-Debug-x64/shared/Microsoft.NETCore.App/9.9.9/libhostpolicy.so

cp bin/FreeBSD.x64.Debug/native/*so bin/testhost/netcoreapp-FreeBSD-Debug-x64/shared/Microsoft.NETCore.App/9.9.9/
cp ../coreclr/bin/Product/FreeBSD.x64.Release/*so bin/testhost/netcoreapp-FreeBSD-Debug-x64/shared/Microsoft.NETCore.App/9.9.9
cp ../coreclr/bin/Product/FreeBSD.x64.Release/System.Private.CoreLib.dll  bin/testhost/netcoreapp-FreeBSD-Debug-x64/shared/Microsoft.NETCore.App/9.9.9
```

Get `https://github.com/wfurt/blob/blob/master/Microsoft.NETCore.App.deps.json` and replace original version in `bin/testhost/netcoreapp-FreeBSD-Debug-x64/shared/Microsoft.NETCore.App/9.9.9`

Correct TestPlatform
```
find bin/ -name RunTests.sh | xargs -I@@ sed -I .old 's/nonlinuxtests/nonfreebsdtests/' @@
```

Now, you should be able to run `run-test.sh` or 'RunTests.sh' under `bin/AnyOS.AnyCPU.Debug` directory.
Second needs argument pointing at `bin/testhost/netcoreapp-FreeBSD-Debug-x64`.



## Troubleshooting and diag

### Useful variables
```
export DOTNET_SKIP_FIRST_TIME_EXPERIENCE=true # skips creating NuGet package cache when running dotnet cli 
export DOTNET_CLI_TELEMETRY_OPTOUT=1          # disables telemetry - broken on FreeBSD
export COREHOST_TRACE=1                       # traces loading of assemblies and other useful info 
export COMPlus_ZapDisable=1                   # ignores native code in assemblies 
export BUILDTOOLS_SKIP_CROSSGEN=1             # attempt to NOT cross-gen - works only in some repos
```