cmake_minimum_required(VERSION 3.20)

project(interation_1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(raytrace
    src/main.cpp
)

# Make headers in include/ visible to the target
target_include_directories(raytrace PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# Nice warnings (compiler-specific)
target_compile_options(raytrace PRIVATE
  $<$<CXX_COMPILER_ID:AppleClang,Clang>:-Wall -Wextra -Wpedantic>
  $<$<CXX_COMPILER_ID:GNU>:-Wall -Wextra -Wpedantic>
)
