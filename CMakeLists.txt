# Minimum required CMake version.
cmake_minimum_required(VERSION 3.8)

# Project name and language.
project(idlib CXX)
message("building Idlib")

# Enable/disable enables fetching of google test.
# The value of this option can be set from the command-line by -Didlib-with-fetch-googletest=(ON|OFF).
option(idlib-with-fetch-googletest
       "enable/disable fetching of google test. ON enables the content fetch, OFF disables this content fetch. Initial value is OFF."
       OFF)

# Enable/disable compilation and execution of unit tests.
# The value of this option can be set from the command-line by -Didlib-with-tests=(ON|OFF).
option(idlib-with-tests
       "enable/disable compilation and execution of unit tests. ON enables compilation and execution of unit tests, OFF disables compilation and execution of unit tests. Initial value is ON."
       ON)

# Enable/disable compilation of demos.
# The value of this option can be set from the command-line by -Didlib-with-demos=(ON|OFF).
option(idlib-with-demos
       "enable/disable compilation of demos. ON enables compilation of demos, OFF disables compilation of demos. Initial value is ON."
       ON)

# Enable/disable compilation of documentation.
# The value of this option can be set from the command-line by -Didlib-with-documentation=(ON|OFF).
option(idlib-with-documentation
       "enable/disable compilation of documentation. ON enables compilation of documentation, OFF disables compilation of documentation. Initial value is ON."
       ON)

include(${CMAKE_CURRENT_SOURCE_DIR}/buildsystem/set_project_default_properties.cmake)

# Ensure the "check" target exists.
if (NOT MSVC)
  if (NOT TARGET check)
    add_custom_target(check)
  endif()
endif()

# Add subdirectories for the library and the tests.
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/library)

if (idlib-with-tests)
  if (NOT TARGET GTest::gtest_main)
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    if (idlib-with-fetch-googletest)
      include(FetchContent)
      FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.16.0.zip
      )
      FetchContent_MakeAvailable(googletest)
    elseif (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../external/googletest/CMakeLists.txt")
      set(BUILD_GMOCK ON CACHE BOOL "" FORCE)
      add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../external/googletest"
                       "${CMAKE_BINARY_DIR}/external/googletest")
    else()
      message(FATAL_ERROR
              "GoogleTest is required to build tests, but neither fetching nor the vendored "
              "external/googletest tree is available. Enable -Didlib-with-fetch-googletest=ON "
              "or provide the vendored dependency.")
    endif()

    if (TARGET gtest AND NOT TARGET GTest::gtest)
      add_library(GTest::gtest ALIAS gtest)
    endif()
    if (TARGET gtest_main AND NOT TARGET GTest::gtest_main)
      add_library(GTest::gtest_main ALIAS gtest_main)
    endif()
  endif()
  enable_testing()
  add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/tests)
endif()

add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-filesystem)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-color)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-chrono)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-type)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-document)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-signal)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-numeric)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-math)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-math-geometry)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-parsing-expression)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/idlib-hll)
