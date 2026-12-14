cmake_minimum_required(VERSION 3.15)
project(libirecovery C)

option(LIBIRECOVERY_BUILD_TOOLS "Build tools." ON)
option(LIBIRECOVERY_BUILD_SHARED_LIBS "Build Shared library." ON)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

include(GNUInstallDirs)

file(GLOB_RECURSE LIBIRECOVERY_HEADER include/*.h)
file(GLOB_RECURSE LIBIRECOVERY_SOURCE src/*.c)

find_path(DIRENT_INCLUDE_DIR dirent.h REQUIRED)

# Generate the built-in device table from data/devices.txt.
set(DEVICES_TXT "${CMAKE_CURRENT_SOURCE_DIR}/data/devices.txt")
set(DEVICES_C "${CMAKE_CURRENT_BINARY_DIR}/devices.c")
file(READ "${DEVICES_TXT}" DEVICES_CONTENT)
string(REPLACE "\r\n" "\n" DEVICES_CONTENT "${DEVICES_CONTENT}")
string(REPLACE "\r" "\n" DEVICES_CONTENT "${DEVICES_CONTENT}")
if(NOT DEVICES_CONTENT MATCHES "^#!format[ \t]+1")
    message(FATAL_ERROR "${DEVICES_TXT} must declare '#!format 1'")
endif()
# Escape semicolons so that comment text does not split the list before the
# comment lines are skipped below.
string(REPLACE ";" "\\;" DEVICES_CONTENT "${DEVICES_CONTENT}")
string(REPLACE "\n" ";" DEVICES_LINES "${DEVICES_CONTENT}")
set(DEVICES_OUT "/* Generated from devices.txt. DO NOT EDIT. */\n#include <stddef.h>\n#include \"libirecovery.h\"\n#include \"devicedb.h\"\n\nstruct irecv_device irecv_devices_builtin[] = {\n")
foreach(DEVICE_LINE IN LISTS DEVICES_LINES)
    if(DEVICE_LINE MATCHES "^[ \t]*$" OR DEVICE_LINE MATCHES "^[ \t]*#")
        continue()
    endif()
    if(NOT DEVICE_LINE MATCHES "^[ \t]*([^ \t]+)[ \t]+([^ \t]+)[ \t]+([^ \t]+)[ \t]+([^ \t]+)[ \t]+(.+[^ \t])[ \t]*$")
        message(FATAL_ERROR "Malformed device database line: ${DEVICE_LINE}")
    endif()
    string(APPEND DEVICES_OUT "    { \"${CMAKE_MATCH_1}\", \"${CMAKE_MATCH_2}\", ${CMAKE_MATCH_3}, ${CMAKE_MATCH_4}, \"${CMAKE_MATCH_5}\" },\n")
endforeach()
string(APPEND DEVICES_OUT "    { NULL, NULL, -1, -1, NULL }\n};\n")
file(WRITE "${DEVICES_C}" "${DEVICES_OUT}")
list(APPEND LIBIRECOVERY_SOURCE "${DEVICES_C}")

set(DEFINITIONS)
list(APPEND DEFINITIONS -DPACKAGE_VERSION="1.4.0")

if(LIBIRECOVERY_BUILD_SHARED_LIBS)
    if(WIN32)
        list(APPEND DEFINITIONS -DDLL_EXPORT)
    endif()
endif()

if(APPLE)
    list(APPEND DEFINITIONS -DHAVE_IOKIT)
endif()

if(WIN32)
    list(APPEND DEFINITIONS -D_CRT_SECURE_NO_WARNINGS)
    list(APPEND DEFINITIONS -DWIN32_LEAN_AND_MEAN)
    list(APPEND DEFINITIONS -DWIN32)
endif()

if (NOT TARGET libimobiledevice-glue)
    find_package(unofficial-libimobiledevice-glue CONFIG REQUIRED)
endif()

add_library(libirecovery SHARED ${LIBIRECOVERY_SOURCE})
add_library(unofficial::libirecovery::libirecovery ALIAS libirecovery)
target_include_directories(libirecovery PUBLIC
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>"
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/src>"
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/patchs>"
    "$<BUILD_INTERFACE:${DIRENT_INCLUDE_DIR}>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>"
)
target_compile_options(libirecovery PRIVATE /FImsvc.h)
target_compile_definitions(libirecovery PRIVATE ${DEFINITIONS})
target_link_libraries(libirecovery
    PRIVATE
        unofficial::libimobiledevice-glue::libimobiledevice-glue
)
if(NOT WIN32 AND NOT APPLE)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(libusb REQUIRED IMPORTED_TARGET libusb-1.0)
    target_link_libraries(libirecovery PRIVATE PkgConfig::libusb)
endif()
set_target_properties(libirecovery PROPERTIES OUTPUT_NAME irecovery-1.0)

if(WIN32)
    target_link_libraries(libirecovery PRIVATE Setupapi)
endif()

if(APPLE)
    target_link_libraries(libirecovery PRIVATE "-framework IOKit" "-framework CoreFoundation")
endif()

if(NOT LIBIRECOVERY_BUILD_SHARED_LIBS)
    target_compile_definitions(libirecovery PUBLIC -DIRECV_STATIC)

    include(cmake_utility)
    utility_install_pdb(libirecovery)
else()
    set_target_properties(libirecovery PROPERTIES DEBUG_POSTFIX "d")
    install(FILES $<TARGET_PDB_FILE:libirecovery> DESTINATION bin OPTIONAL)
endif()

install(TARGETS libirecovery EXPORT unofficial-libirecovery)

install(
    EXPORT unofficial-libirecovery
    FILE unofficial-libirecovery-config.cmake
    DESTINATION "${CMAKE_INSTALL_DATAROOTDIR}/unofficial-libirecovery"
    NAMESPACE unofficial::libirecovery::
)

install(
    FILES ${LIBIRECOVERY_HEADER}
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)

set(LIMD_GLUE_VERSION 1.3)
set(PACKAGE_NAME libirecovery)
set(PACKAGE_VERSION 1.4.0)
set(prefix "")
set(exec_prefix "\${prefix}")
set(libdir "\${prefix}/lib")
set(includedir "\${prefix}/include")

configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/src/libirecovery-1.0.pc.in"
    "${CMAKE_CURRENT_BINARY_DIR}/libirecovery-1.0.pc"
    @ONLY
)
install(
    FILES "${CMAKE_CURRENT_BINARY_DIR}/libirecovery-1.0.pc"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig"
)

if(LIBIRECOVERY_BUILD_TOOLS)
    add_executable(irecovery "tools/irecovery.c")
    target_compile_definitions(irecovery PRIVATE
        -DPACKAGE_VERSION="1.4.0"
        -DPACKAGE_URL="https://github.com/libimobiledevice/libirecovery"
        -DPACKAGE_BUGREPORT="https://github.com/libimobiledevice/libirecovery/issues"
    )
    if(NOT LIBIRECOVERY_BUILD_SHARED_LIBS)
        target_compile_definitions(irecovery PRIVATE -DIRECV_STATIC)
    endif()
    if(WIN32)
        target_compile_definitions(irecovery PRIVATE
            -D_CRT_SECURE_NO_WARNINGS
            -DWIN32_LEAN_AND_MEAN
            -DWIN32
        )
        find_package(unofficial-getopt-win32 REQUIRED)
        target_link_libraries(irecovery PRIVATE unofficial::getopt-win32::getopt Ws2_32)
    endif()
    if(APPLE)
        target_compile_definitions(irecovery PRIVATE -DHAVE_IOKIT)
        target_link_libraries(irecovery PRIVATE "-framework IOKit" "-framework CoreFoundation")
    endif()
    if(NOT WIN32 AND NOT APPLE)
        find_package(PkgConfig REQUIRED)
        pkg_check_modules(libusb REQUIRED IMPORTED_TARGET libusb-1.0)
        target_link_libraries(irecovery PRIVATE PkgConfig::libusb)
    endif()
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(readline REQUIRED IMPORTED_TARGET readline)
    target_link_libraries(irecovery PRIVATE libirecovery PkgConfig::readline)
    install(
        TARGETS irecovery
        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    )
endif()
