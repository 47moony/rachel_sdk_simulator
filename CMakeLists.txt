# See how to install SDL2: https://wiki.libsdl.org/SDL2/Installation
cmake_minimum_required(VERSION 3.8)
if(POLICY CMP0074)
    cmake_policy(SET CMP0074 NEW)
endif()
project(LGFX_SDL)

add_definitions(-DLGFX_SDL)
set(SDL2_ROOT "" CACHE PATH "Root directory of an SDL2 installation")
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

file(GLOB Target_Files RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} CONFIGURE_DEPENDS
    *.cpp
    Lib/LovyanGFX/src/lgfx/Fonts/efont/*.c
    Lib/LovyanGFX/src/lgfx/Fonts/IPA/*.c
    Lib/LovyanGFX/src/lgfx/utility/*.c
    Lib/LovyanGFX/src/lgfx/v1/*.cpp
    Lib/LovyanGFX/src/lgfx/v1/misc/*.cpp
    Lib/LovyanGFX/src/lgfx/v1/panel/Panel_Device.cpp
    Lib/LovyanGFX/src/lgfx/v1/panel/Panel_FrameBufferBase.cpp
    Lib/LovyanGFX/src/lgfx/v1/platforms/sdl/*.cpp
)

file(GLOB_RECURSE RACHELE_SRCS
    rachel/apps/*.c
    rachel/apps/*.cpp
    rachel/hal/hal_simulator/*.c
    rachel/hal/hal_simulator/*.cpp
)
set(RACHELE_SRCS_EXTRA
    rachel/rachel.cpp
    rachel/hal/hal.cpp
    rachel/hal/lgfx_fx/lgfx_fx.cpp
)
set(NOFRENDO_INCS
    rachel/apps/app_nofrendo/nofrendo
    rachel/apps/app_nofrendo/nofrendo/cpu
    rachel/apps/app_nofrendo/nofrendo/libsnss
    rachel/apps/app_nofrendo/nofrendo/mappers
    rachel/apps/app_nofrendo/nofrendo/nes
    rachel/apps/app_nofrendo/nofrendo/sndhrdw
)

add_executable(LGFX_SDL ${Target_Files} ${RACHELE_SRCS} ${RACHELE_SRCS_EXTRA})
target_include_directories(LGFX_SDL PUBLIC "Lib/LovyanGFX/src/" ${NOFRENDO_INCS})

add_subdirectory("Lib/mooncake")

if(CMAKE_SYSTEM_NAME MATCHES "Linux")
    find_package(SDL2 REQUIRED SDL2)
    include_directories(${SDL2_INCLUDE_DIRS})
    target_link_libraries(LGFX_SDL PRIVATE -lpthread ${SDL2_LIBRARIES} mooncake)
elseif(CMAKE_SYSTEM_NAME MATCHES "Windows")
    if(NOT SDL2_ROOT AND DEFINED ENV{SDL2_ROOT})
        set(SDL2_ROOT "$ENV{SDL2_ROOT}")
    endif()

    set(_SDL2_HINTS
        "${SDL2_ROOT}"
        "${SDL2_ROOT}/cmake"
        "${SDL2_ROOT}/x86_64-w64-mingw32"
        "${SDL2_ROOT}/x86_64-w64-mingw32/lib/cmake/SDL2"
        "C:/SDL2"
        "C:/SDL2/cmake"
        "C:/SDL2/x86_64-w64-mingw32"
        "C:/SDL2/x86_64-w64-mingw32/lib/cmake/SDL2"
    )

    find_package(SDL2 CONFIG REQUIRED HINTS ${_SDL2_HINTS})
    target_include_directories(LGFX_SDL PRIVATE
        "${SDL2_ROOT}/x86_64-w64-mingw32/include"
        "C:/SDL2/x86_64-w64-mingw32/include"
        "C:/SDL2/include"
    )

    target_link_libraries(LGFX_SDL PRIVATE SDL2::SDL2 mooncake)

    set(_SDL2_DLL_CANDIDATES
        "${SDL2_ROOT}/x86_64-w64-mingw32/bin/SDL2.dll"
        "C:/SDL2/x86_64-w64-mingw32/bin/SDL2.dll"
    )
    foreach(_SDL2_DLL ${_SDL2_DLL_CANDIDATES})
        if(EXISTS "${_SDL2_DLL}")
            add_custom_command(TARGET LGFX_SDL POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy_if_different
                "${_SDL2_DLL}"
                $<TARGET_FILE_DIR:LGFX_SDL>)
            break()
        endif()
    endforeach()

    add_compile_options("$<$<C_COMPILER_ID:MSVC>:/utf-8>")
    add_compile_options("$<$<CXX_COMPILER_ID:MSVC>:/utf-8>")
    add_compile_options("$<$<CXX_COMPILER_ID:MSVC>:/Zc:__cplusplus>")
    add_compile_definitions(WIN32_LEAN_AND_MEAN NOMINMAX)
elseif(CMAKE_SYSTEM_NAME MATCHES "Darwin")
    find_package(SDL2 REQUIRED COMPONENTS SDL2)
    target_link_libraries(LGFX_SDL PRIVATE SDL2::SDL2)
endif()

target_compile_features(LGFX_SDL PUBLIC cxx_std_17)
