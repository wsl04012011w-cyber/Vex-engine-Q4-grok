cmake_minimum_required(VERSION 3.22.1)

project(VexEngine VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Standalone optimized llama.cpp engine. No Android application/JNI wrapper.
set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_COMMON OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_TOOLS OFF CACHE BOOL "" FORCE)
set(LLAMA_OPENSSL OFF CACHE BOOL "" FORCE)
set(GGML_NATIVE OFF CACHE BOOL "" FORCE)
set(GGML_OPENMP OFF CACHE BOOL "" FORCE)
set(GGML_VULKAN OFF CACHE BOOL "" FORCE)
set(GGML_OPENCL OFF CACHE BOOL "" FORCE)

# Stable optimized ARM CPU backends.
set(GGML_CPU_KLEIDIAI ON CACHE BOOL "" FORCE)
set(GGML_CPU_REPACK ON CACHE BOOL "" FORCE)

# Experimental generic Q8_0 DotProd path stays disabled by default.
set(_vex_q8_unroll "$ENV{VEX_Q8_UNROLL}")
if ("${_vex_q8_unroll}" STREQUAL "")
    set(_vex_q8_unroll "4")
endif()
if (NOT "${_vex_q8_unroll}" STREQUAL "2" AND
    NOT "${_vex_q8_unroll}" STREQUAL "4" AND
    NOT "${_vex_q8_unroll}" STREQUAL "8")
    message(FATAL_ERROR "VEX_Q8_UNROLL must be 2, 4, or 8")
endif()
set(GGML_ARM_Q8_0_DOTPROD_UNROLL "${_vex_q8_unroll}" CACHE STRING "" FORCE)

set(_vex_q8_experiment "$ENV{VEX_Q8_EXPERIMENT}")
if ("${_vex_q8_experiment}" STREQUAL "")
    set(_vex_q8_experiment "OFF")
endif()
if (NOT "${_vex_q8_experiment}" STREQUAL "ON" AND
    NOT "${_vex_q8_experiment}" STREQUAL "OFF")
    message(FATAL_ERROR "VEX_Q8_EXPERIMENT must be ON or OFF")
endif()
set(GGML_ARM_Q8_0_DOTPROD_EXPERIMENT "${_vex_q8_experiment}" CACHE BOOL "" FORCE)

if (_vex_q8_experiment STREQUAL "ON")
    set(GGML_CPU_KLEIDIAI OFF CACHE BOOL "" FORCE)
    set(GGML_CPU_REPACK OFF CACHE BOOL "" FORCE)
    message(STATUS "Vex Q8_0 experiment enabled: KleidiAI and CPU_REPACK disabled for kernel isolation")
else()
    message(STATUS "Vex stable profile: KleidiAI and CPU_REPACK enabled")
endif()

if (ANDROID_ABI STREQUAL "arm64-v8a")
    set(GGML_SYSTEM_ARCH "ARM" CACHE STRING "" FORCE)
    set(GGML_CPU_ARM_ARCH "armv8.2-a+fp16+dotprod" CACHE STRING "" FORCE)
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O3 -mtune=cortex-a78 -ffunction-sections -fdata-sections")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 -mtune=cortex-a78 -ffunction-sections -fdata-sections")
    add_link_options("-Wl,--gc-sections" "-Wl,--icf=safe")
elseif (ANDROID_ABI STREQUAL "x86_64")
    set(GGML_SYSTEM_ARCH "x86" CACHE STRING "" FORCE)
endif()

add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp" llama.cpp-build EXCLUDE_FROM_ALL)
