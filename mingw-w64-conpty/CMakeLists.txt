cmake_minimum_required(VERSION 3.20)
project(conpty LANGUAGES C CXX)

include(GNUInstallDirs)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(fmt CONFIG REQUIRED)

set(CONPTY_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/server/DeviceHandle.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/server/WinNTControl.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/winconpty/winconpty.cpp"
)

list(FILTER CONPTY_SOURCES EXCLUDE REGEX ".*(precomp|pch|stdafx)\\.cpp$")

add_library(conpty_objs OBJECT ${CONPTY_SOURCES})

target_include_directories(conpty_objs PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/src/inc"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/winconpty"
    "${CMAKE_CURRENT_SOURCE_DIR}/dep"
    "${CMAKE_CURRENT_SOURCE_DIR}/dep/Console"
    "${CMAKE_CURRENT_SOURCE_DIR}/dep/NT"
    "${CMAKE_CURRENT_SOURCE_DIR}/dep/Win32K"
    "${CMAKE_CURRENT_SOURCE_DIR}/oss/chromium"
)

target_compile_definitions(conpty_objs PRIVATE
    UNICODE
    _UNICODE
)

if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64|aarch64")
    target_compile_definitions(conpty_objs PRIVATE _M_ARM64)
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "AMD64|x86_64")
    target_compile_definitions(conpty_objs PRIVATE _M_AMD64)
else()
    target_compile_definitions(conpty_objs PRIVATE _M_IX86)
endif()

target_compile_options(conpty_objs PRIVATE
    -fms-extensions
    -mms-bitfields
    -Wno-unknown-pragmas
    -Wno-nonportable-include-path
    -Wno-ignored-attributes
    -Wno-pragma-pack
)

add_library(conpty SHARED $<TARGET_OBJECTS:conpty_objs>)

set_target_properties(conpty PROPERTIES
    PREFIX ""
    OUTPUT_NAME "conpty"
    SUFFIX ".dll"
    IMPORT_PREFIX "lib"
    IMPORT_SUFFIX ".dll.a"
)

target_link_options(conpty PRIVATE
    -fuse-ld=lld
    -static-libstdc++
)

target_link_libraries(conpty PRIVATE
    fmt::fmt
    kernel32
    ntdll
    advapi32
    user32
    ole32
    uuid
)

add_library(conpty_static STATIC $<TARGET_OBJECTS:conpty_objs>)

set_target_properties(conpty_static PROPERTIES
    PREFIX "lib"
    OUTPUT_NAME "conpty"
    SUFFIX ".a"
)

install(TARGETS conpty_static
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)

install(TARGETS conpty
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)

install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/src/winconpty/winconpty.h"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)
