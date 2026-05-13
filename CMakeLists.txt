cmake_minimum_required(VERSION 4.0)

project(colorfactory LANGUAGES C)

add_executable(colorfactory)

target_sources(colorfactory PRIVATE
    src/main.c
)

target_link_libraries(colorfactory PRIVATE
    SDL3::SDL3
    SDL3_mixer::SDL3_mixer
    opengl
    stb
)
