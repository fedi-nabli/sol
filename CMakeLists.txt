cmake_minimum_required(VERSION 3.20)

project(sol)

option(DEBUG "Add debug flags" OFF)

if (DEBUG)
  message(STATUS "Configuring build for debug")
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wunused -Werror -std=c11 -O3 -pedantic -luuid -ggdb -fsanitize=address -fsanitize=undefined -fno-emit-frame-pointer -pg")
else()
  message(STATUS "Configuring build for production")
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wunused -Werror -std=c11 -O3 -pedantic -luuid")
endif()

set(EXECUTABLE_OUTPUT_PATH ${CMAKE_SOURCE_DIR})

file(GLOB SOURCES src/*.c)

set(AUTHOR "Fedi Nabli")

add_executable(sol ${SOURCES})

