cmake_minimum_required(VERSION 3.12)
project(algorithm C)

set(CMAKE_C_STANDARD 99)
aux_source_directory(. FILE_SRC)
add_executable(algorithm ${FILE_SRC} 1greedy_algorithm.c 2divide_and_rule_algorithm.c 3dynamic_planning_algorithm.c)