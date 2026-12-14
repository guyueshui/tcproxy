cmake_minimum_required(VERSION 3.20)
project(tcproxy)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

aux_source_directory(${CMAKE_SOURCE_DIR}/src SRCS)

add_executable(tcproxy ${SRCS})
target_include_directories(tcproxy PRIVATE
    ${CMAKE_SOURCE_DIR}/third_party/include
    ../LearningCXX/playground/scratch/include)
target_compile_options(tcproxy PRIVATE -Wall -Wextra)
target_link_directories(tcproxy PRIVATE
    ../LearningCXX/playground/build)

find_package(yaml-cpp REQUIRED)
target_link_libraries(tcproxy PRIVATE utils yaml-cpp::yaml-cpp)