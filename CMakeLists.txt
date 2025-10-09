cmake_minimum_required(VERSION 2.8)
project(A-plus-B)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(${PROJECT_SOURCE_DIR}/)

add_executable(code solution.cpp)