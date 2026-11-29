cmake_minimum_required (VERSION 3.8) # 3.8 includes support for C++17 in CXX_STANDARD (https://cmake.org/cmake/help/latest/prop_tgt/CXX_STANDARD.html#prop_tgt:CXX_STANDARD)

project (dfgTest LANGUAGES CXX)

# Setting ASAN and UBSAN off by default due to random output loop of "AddressSanitizer:DEADLYSIGNAL" when run
# on some platforms.
option(DFG_USE_ASAN "Enable ASAN" OFF)
option(DFG_USE_UBSAN "Enable UBSAN" OFF)

# Example: line below can be used to set clang++ as compiler e.g. on Ubuntu
# SET(CMAKE_CXX_COMPILER    "/usr/bin/clang++")

# Example: using libc++ as standard library e.g. on Ubuntu
#     May need to install these first: sudo apt install libc++-dev libc++abi-dev
# add_compile_options("-stdlib=libc++")
#     https://stackoverflow.com/questions/51904938/linker-error-with-cmake-and-libcxx
# set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -stdlib=libc++ -lc++abi")

message("Compiler         = " ${CMAKE_CXX_COMPILER})
message("Compiler version = " ${CMAKE_CXX_COMPILER_VERSION})

include_directories ("${PROJECT_SOURCE_DIR}/"
	"${PROJECT_SOURCE_DIR}/../externals/"
	"${PROJECT_SOURCE_DIR}/../")

# TODO: Set VC warning level to W4

# Note: if changing the C++ standard requirement, see if also
#       dfg/qt/qmakeTools/dfgQmakeUtil.pri
#       and settings in .vcxproj-files need to be changed.
set(CMAKE_CXX_STANDARD "17" CACHE STRING "C++ standard")
set_property(CACHE CMAKE_CXX_STANDARD PROPERTY STRINGS 17 20 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON) # Prevents 'decaying' to earlier standard if requested standard is not available
set(CMAKE_CXX_EXTENSIONS OFF)       # Prevents using e.g. -std=gnu++17 instead of -std=c++17
if(MSVC)
    # CMAKE_VERBOSE_MAKEFILE doesn't work on MSVC and didn't seem to have similar alternative as of 2023-03, related links:
    #   https://stackoverflow.com/questions/71353348/how-to-perform-verbose-builds-of-a-cmake-project-with-visual-studio-2019-generat
    #   https://stackoverflow.com/questions/57168248/show-compiler-command-line-of-cmake-with-visual-studio-2019
else()
    set(CMAKE_VERBOSE_MAKEFILE ON)      # Sets more verbose compiler output during build
endif()

if("${CMAKE_BUILD_TYPE}" STREQUAL "")
    message("CMAKE_BUILD_TYPE not defined, defaulting to 'Debug'")
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# In debug-builds, using throwing asserts to be able to test expected assert failures.
message("CMAKE_BUILD_TYPE = " ${CMAKE_BUILD_TYPE})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    message("    Debug-build -> adding definition DFG_DEBUG_ASSERT_WITH_THROW=1")
    add_definitions(-DDFG_DEBUG_ASSERT_WITH_THROW=1)
endif()

if(MSVC)
    set(DFG_USE_ASAN ON)
    set(DFG_USE_UBSAN OFF) # As of 2026-04 MSVC2026 didn't seem to have UBSAN
    if(MSVC_VERSION LESS_EQUAL 1929)
        message("    Disabling ASAN due to MSVC 2019 or earlier")
        set(DFG_USE_ASAN OFF)
    endif()
endif()

# Based quick test with an installation of MinGW 11.x, using ASAN and UBSAN caused build failure with
#   cannot find -lasan
#   cannot find -lubsan
# So disabling on MinGW
if(MINGW)
    #message("    Disabling ASAN due to MinGW")
    set(DFG_USE_ASAN OFF)
    set(DFG_USE_UBSAN OFF)
endif()

if(DFG_USE_ASAN)
    message("    Using ASAN")
    add_compile_options("-fsanitize=address")
endif()
if(DFG_USE_UBSAN)
    message("    Using UBSAN")
    add_compile_options("-fsanitize=undefined")
endif()

message("    C++ standard is ${CMAKE_CXX_STANDARD}")

SET(HEADERS
    stdafx.h
    dfgTest.hpp
)

set(SOURCE
    ${SOURCE}
    ../dfg/dfgCppAll.cpp
    dfgTest.cpp
    dfgTestAlg.cpp
    dfgTestBase.cpp
    dfgTestBits.cpp
    dfgTestCharts.cpp
    dfgTestColour.cpp
    dfgTestConcurrency.cpp
    dfgTestCont.cpp
    dfgTestCont_MapSetVector.cpp
    dfgTestCont_TableCsv.cpp
    dfgTestCont_tables.cpp
    dfgTestContMapVectorPerformance.cpp
    dfgTestCrypt.cpp
    dfgTestCsvPerformance.cpp
    dfgTestDataAnalysis.cpp
    dfgTestDebug.cpp
    dfgTestFunc.cpp
    dfgTestGuid.cpp
    dfgTestHash.cpp
    dfgTestIncludeAll.cpp
    dfgTestIo.cpp
    dfgTestIoDelimitedTextReader.cpp
    dfgTestIoDelimitedTextWriter.cpp
    dfgTestIter.cpp
    dfgTestMath.cpp
    dfgTestMemory.cpp
    dfgTestMisc.cpp
    dfgTestNumeric.cpp
    dfgTestOs.cpp
    dfgTestPhysics.cpp
    dfgTestRand.cpp
    dfgTestStr.cpp
    dfgTestStr_StringViews.cpp
    dfgTestTime.cpp
    dfgTestUtf.cpp
    stdafx.cpp
   ../externals/gtest/gtest-all.cc
)

add_executable(dfgTestCmake ${SOURCE} ${HEADERS})

if(DFG_USE_ASAN AND NOT MSVC)
    target_link_options(dfgTestCmake PUBLIC -fsanitize=address)
endif()
if(DFG_USE_UBSAN)
    target_link_options(dfgTestCmake PUBLIC -fsanitize=undefined)
    target_compile_options(dfgTestCmake PUBLIC -DDFGTEST_USING_UBSAN=1)
else()
    target_compile_options(dfgTestCmake PUBLIC -DDFGTEST_USING_UBSAN=0)
endif()

if(MINGW)
    set(MinGW_libs "shlwapi")
    # In MinGW 7.3.0 not having psapi caused "error: undefined reference to `GetProcessMemoryInfo'" during linking,
    # but error did not occur on MinGW 11.2.0.
    # -> when building on MinGW 7.x, adding psapi.
    if ("${CMAKE_CXX_COMPILER_VERSION}" MATCHES "^7.")
        message("Adding psapi-library for linking due to old MinGW version")
        set(MinGW_libs ${MinGW_libs} "psapi")
    endif()

    TARGET_LINK_LIBRARIES(dfgTestCmake ${MinGW_libs})
endif()

if(UNIX)
    TARGET_LINK_LIBRARIES(dfgTestCmake pthread)
endif()
