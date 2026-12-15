cmake_minimum_required(VERSION 3.15)

project(LeaverCMake)

set(CMAKE_CXX_STANDARD 17)

add_library(Leaver SHARED
    Leaver.cpp
)

add_executable(LeaverApp
    main.cpp
)

target_link_libraries(LeaverApp PRIVATE Leaver)
set_target_properties(Leaver PROPERTIES
    WINDOWS_EXPORT_ALL_SYMBOLS ON
)