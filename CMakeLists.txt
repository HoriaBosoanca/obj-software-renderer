cmake_minimum_required(VERSION 4.1)
project(obj_software_renderer)
set(CMAKE_CXX_STANDARD 26)

set(CMAKE_EXE_LINKER_FLAGS "-static")
if (WIN32)
    # this version of clion comes with a broken libwinpthread which can't be statically compiled
    set(CMAKE_EXE_LINKER_FLAGS "-static-libgcc -static-libstdc++")
endif ()
include(FetchContent)
add_executable(obj_software_renderer
    src/main.cpp
    src/model.cpp
    src/draw.cpp
)

set(USE_SDL ON)
if (USE_SDL)
    set(BACKEND src/backends/SDL.cpp)
    set(BIN_DIR ${CMAKE_SOURCE_DIR}/build/SDL)

    if (NOT WIN32)
        # SDL can't compile statically on linux
        set(CMAKE_EXE_LINKER_FLAGS "-static-libgcc -static-libstdc++")
    endif ()
    FetchContent_Declare(
        SDL3
        GIT_REPOSITORY https://github.com/libsdl-org/SDL
        GIT_TAG release-3.4.14
        GIT_SHALLOW TRUE
    )
    set(SDL_SHARED OFF CACHE BOOL "" FORCE)
    set(SDL_STATIC ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(SDL3)
    target_link_libraries(obj_software_renderer PRIVATE SDL3::SDL3-static)
    if (WIN32)
        target_link_libraries(obj_software_renderer PRIVATE
            winmm
            imm32
            version
            setupapi
        )
    endif ()
else ()
    set(BACKEND src/backends/stb.cpp)
    set(BIN_DIR ${CMAKE_SOURCE_DIR}/build/stb)

    FetchContent_Declare(
        stb
        GIT_REPOSITORY https://github.com/nothings/stb.git
        GIT_TAG master
        GIT_SHALLOW TRUE
    )
    FetchContent_MakeAvailable(stb)
    target_include_directories(obj_software_renderer PRIVATE
        ${stb_SOURCE_DIR}
    )
endif ()
target_sources(obj_software_renderer PRIVATE ${BACKEND})
set_target_properties(obj_software_renderer PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${BIN_DIR})
