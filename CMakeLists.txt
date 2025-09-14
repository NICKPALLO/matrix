cmake_minimum_required (VERSION 3.8)

project (matrixLib)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/lib")

add_library(matrixLib STATIC matrix.cpp)