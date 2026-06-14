cmake_minimum_required(VERSION 3.10)
project(LearnOpenGL)

set(CMAKE_CXX_STANDARD 17)

# Include local GLAD headers
include_directories(include)

# Find system libraries
find_package(PkgConfig REQUIRED)
pkg_check_modules(GLFW REQUIRED glfw3)
find_package(OpenGL REQUIRED)

add_executable(LearnOpenGL main.cpp src/glad.c)

# LINKING STAGE: Make sure these exact targets are listed
target_link_libraries(LearnOpenGL 
    ${GLFW_LIBRARIES} 
    OpenGL::GL 
    dl
)
