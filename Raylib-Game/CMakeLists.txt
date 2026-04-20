cmake_minimum_required(VERSION 3.20)
project(Raylib_Game C)

set(CMAKE_C_STANDARD 11)

# 1. Find the raylib package
find_package(raylib REQUIRED)

add_executable(Raylib_Game main.c)

# 2. Link the library to your executable
target_link_libraries(Raylib_Game PRIVATE raylib)