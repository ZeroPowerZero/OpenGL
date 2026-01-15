cmake_minimum_required(VERSION 3.15)
project(OpenGLProject LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(glfw3 CONFIG REQUIRED)

add_executable(app
    src/main.cpp
    src/glad.c
)

target_include_directories(app PRIVATE include)

target_link_libraries(app PRIVATE glfw opengl32)
