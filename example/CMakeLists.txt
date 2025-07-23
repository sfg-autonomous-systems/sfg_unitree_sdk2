cmake_minimum_required(VERSION 3.10)
project(example)

find_package(unitree_sdk2_static REQUIRED)
add_executable(example "main.cpp")
target_link_libraries(example PRIVATE unitree_sdk2_static)
