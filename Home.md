# How to build Mumble 1.4.287


## 1. Visual Studio 2022

old version: 17.12.4

C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe

env setting ( search x64 naitve ):

"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"

Upgrade to 17.13.4

C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe

C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\Ninja\ninja.exe

C:\Program Files\Microsoft Visual Studio\2022\Community>ninja --version

1.12.1

C:\Program Files\Microsoft Visual Studio\2022\Community>cmake --version

cmake version 3.30.5-msvc23

## 2. Build document

Refer to document:

https://github.com/mumble-voip/mumble/blob/v1.4.287/docs/dev/build-instructions/build_static.md

[

...

Important: If you want to include the Ice RPC framework support when building the server, 

you have to also use vcpkg to install zeroc-ice. 

At the moment Ice can't be built using cmake though and therefore there does not exists a native vcpkg port (install target) for it.

]

https://github.com/mumble-voip/vcpkg/releases/tag/2025-02

https://github.com/mumble-voip/vcpkg/archive/refs/tags/2025-02.zip

https://github.com/mumble-voip/mumble/archive/refs/tags/v1.4.287.zip

rename

vcpkg-2025-02\ports\zeroc-ice to vcpkg-2025-02\ports\zeroc-ice_old

rename

vcpkg-2025-02\ports\zeroc-ice-mumble to vcpkg-2025-02\ports\zeroc-ice

Then 

vcpkg install zeroc-ice --triplet x64-windows-static-md

## 3. build vcpkg 

( take several hours, use space > 50G )

Use powershell to run

Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

Then run

mumble-1.4.287\scripts\vcpkg\get_mumble_dependencies.ps1

You can edit the script to change the vcpkg folder path in the script ( to use a folder which has enough free space ).
e.g. Change to c:\vcpkg

Not sure if need to set environment variables, e.g.
VCPKG_DEFAULT_TRIPLET=x64-windows-static-md
VCPKG_ROOT=c:\vcpkg


## 4. Build mumble

git clone https://github.com/mumble-voip/mumble.git mumble_1_4_287 --branch v1.4.287 --single-branch --recursive

Make a build folder under mumble-1.4.287

In visual studio 2022 x64 Native command line console, run the following command.

cmake -G "Ninja" "-DVCPKG_TARGET_TRIPLET=x64-windows-static-md" "-Dstatic=ON" "-DCMAKE_TOOLCHAIN_FILE=<vcpkg_root>/scripts/buildsystems/vcpkg.cmake" "-DIce_HOME=<vcpkg_root>/installed/x64-windows-static-md" "-DCMAKE_BUILD_TYPE=Release" ..

Then use ninja to build.

Release build by default don't have debug symbols. 

If want to debug, can update

C:\github\mumble_1_4_287\cmake\compiler.cmake

`
if(MSVC)
	add_compile_options(
		"$<$<CONFIG:Release>:/Ox>"
		"$<$<CONFIG:Release>:/fp:fast>"
	)
`
-->

`
if(MSVC)
`

Change 

C:\github\mumble_1_4_287\build_n\CMakeCache.txt

Remove /O2, change /Ob2 to /Od /Zi

In link part add /debug

//Flags used by the linker during all build types.

CMAKE_EXE_LINKER_FLAGS:STRING=/machine:x64 /debug


//Flags used by the linker during the creation of modules during

// all build types.

CMAKE_MODULE_LINKER_FLAGS:STRING=/machine:x64 /debug


//Flags used by the linker during the creation of shared libraries

// during all build types.

CMAKE_SHARED_LINKER_FLAGS:STRING=/machine:x64 /debug


(Not sure if this way is good or not)

Then run cmake and ninja

