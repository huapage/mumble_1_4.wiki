Tested under Apple M2 chip, macOS version 13.3.1

Use prebuild library.

https://github.com/mumble-voip/vcpkg/releases/download/2024-05/mumble_env.x64-osx-release.2024-05-19.5eaf0d45f.tar.xz

extract to home folder, renaem as mumble_env_2024

Then make a build folder.

May need to copy some qt5 resources from vcpkg x64-osx-release to x64-osx

run

cmake "-DVCPKG_TARGET_TRIPLET=x64-osx-release" "-Dstatic=ON" "-DCMAKE_TOOLCHAIN_FILE=~/mumble_env_2024/scripts/buildsystems/vcpkg.cmake" "-DIce_HOME=~/mumble_env_2024/installed/x64-osx-release" "-DCMAKE_BUILD_TYPE=Release" ..

then

make

Then copy some plugins from released 1.4.287 ( codec etc. ), then can run.

