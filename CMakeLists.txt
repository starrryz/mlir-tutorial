cmake_minimum_required(VERSION 3.20.0)

project(mlir-tutorial LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 17 CACHE STRING "C++ standard to conform to")
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(BUILD_DEPS ON)

find_package(MLIR REQUIRED CONFIG)

message(STATUS "Using MLIRConfig.cmake in: ${MLIR_DIR}")
message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")

set(MLIR_BINARY_DIR ${CMAKE_BINARY_DIR})

include(AddLLVM)
include(TableGen)

list(APPEND CMAKE_MODULE_PATH "${MLIR_CMAKE_DIR}")
include(AddMLIR)
include_directories(${LLVM_INCLUDE_DIRS})
include_directories(${MLIR_INCLUDE_DIRS})
include_directories(${PROJECT_SOURCE_DIR})
include_directories(${PROJECT_SOURCE_DIR}/externals/llvm-project)
include_directories(${PROJECT_BINARY_DIR})
include_directories(/compiler/test/llvm-project)

# 优先用 /opt 里的 OR-Tools
set(_ORTOOLS_OPT_HINTS
  /opt/or-tools_x86_64_Ubuntu-22.04_cpp_v9.14.6206/lib/cmake/ortools
)
find_package(ortools CONFIG QUIET PATHS ${_ORTOOLS_OPT_HINTS} NO_DEFAULT_PATH)

if(ortools_FOUND)
  message(STATUS "Using OR-Tools from /opt: ${ortools_DIR}")
else()
  message(STATUS "OR-Tools not in /opt, fetching v9.11 ...")
  include(FetchContent)
  FetchContent_Declare(
    or-tools
    GIT_REPOSITORY https://github.com/google/or-tools.git
    GIT_TAG        v9.11
  )
  FetchContent_MakeAvailable(or-tools)
endif()


add_subdirectory(tests)
add_subdirectory(tools)
add_subdirectory(lib)
