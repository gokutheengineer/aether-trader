cmake_minimum_required(VERSION 3.28)
project(aether_trader LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)  # clang-tidy and editors read build/compile_commands.json

add_compile_options(-Wall -Wextra -Wpedantic -Werror)

add_executable(hello src/main.cpp)

enable_testing()
add_test(NAME hello_runs COMMAND hello)
