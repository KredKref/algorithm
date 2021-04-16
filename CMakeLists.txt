cmake_minimum_required(VERSION 3.12)
project(algorithm C)

set(CMAKE_C_STANDARD 99)
include_directories(header)
aux_source_directory(. FILE_SRC)
aux_source_directory(./sort SORT_SRC)
aux_source_directory(./linklist LINK_LIST_SRC)
add_executable(algorithm ${FILE_SRC} ${SORT_SRC} ${LINK_LIST_SRC})