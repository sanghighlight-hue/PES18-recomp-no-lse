cmake_minimum_required(VERSION 3.20)
project(pes2017recomp CXX)

# ARMv8.2-A baseline for the phone build: without it the NDK emits calls to the
# outline-atomics helpers for every guest lwarx/stwcx. (std::atomic CAS) instead
# of one LSE instruction. Every phone since the Snapdragon 845 / Cortex-A75 has it;
# the app checks /proc/cpuinfo before loading (NativeBridge.kt). Turn off for a
# build that must run on ARMv8.0 cores.
option(PES_ARMV82 "Build for ARMv8.2-A (LSE atomics, fp16, dotprod) on Android" OFF)
if(ANDROID AND PES_ARMV82)
    string(APPEND CMAKE_C_FLAGS " -march=armv8.2-a+fp16+dotprod")
    string(APPEND CMAKE_CXX_FLAGS " -march=armv8.2-a+fp16+dotprod")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# For the checks that assert rather than report, so `ctest` is a yes or a no.
# Everything registered runs without game files, a disc or a GPU.
enable_testing()
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

# Android brings its own window, input and audio (runtime/android/), so SDL is
# off there whatever the cache says -- and a default the Gradle build does not
# have to repeat.
if(ANDROID)
    set(PES17_USE_SDL OFF CACHE BOOL "Use SDL3 (not on Android)" FORCE)
endif()
option(PES17_USE_SDL "Use SDL3 for gamepad input (and later window/audio)" ON)
option(PES17_TRACE_INDIRECT "Report indirect calls with no recompiled target instead of jumping to null" ON)
option(PES17_LOGGING "Emit the runtime's log" OFF)
option(PES17_PORTABLE "Link the C++ runtime statically, for a binary that runs on other machines" OFF)
option(PES17_DIAGNOSTICS "Build the traces, dumps, statistics, reports and test harness (runtime/diagnostics.h)" OFF)
