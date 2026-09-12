cmake_minimum_required(VERSION 3.25)
project(libmeval C)

set(CMAKE_C_STANDARD_REQUIRED C11)

add_library(meval SHARED src/meval.c include/meval/iconfig.h include/meval/meval.h)

include_directories(meval include)

add_executable("meval-repl" src/repl.c)
target_link_libraries("meval-repl" meval m)
