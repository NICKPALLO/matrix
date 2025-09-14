cmake_minimum_required (VERSION 3.8)

project(matrixLibExample)

# Для исполняемых файлов (.exe, .out)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/out")
link_directories("${CMAKE_SOURCE_DIR}/../lib")

add_executable(matrixLibExample main.cpp)

target_include_directories(matrixLibExample PRIVATE "${CMAKE_SOURCE_DIR}/..")


target_link_libraries(matrixLibExample PRIVATE matrixLib)