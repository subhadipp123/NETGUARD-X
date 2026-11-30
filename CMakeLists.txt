cmake_minimum_required(VERSION 3.20)

project(NETGUARD_X
    VERSION 1.0.0
    DESCRIPTION "Cross-Platform Network Security Monitoring and Digital Forensics Platform"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(netguard
    src/main.cpp
)

target_compile_options(netguard PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)
