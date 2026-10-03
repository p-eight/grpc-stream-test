cmake_minimum_required(VERSION 3.24)

set(GRPC_STREAM_COMPILER "" CACHE STRING "C++ compiler family: clang or gcc (use a fresh build directory when changing it)")
set_property(CACHE GRPC_STREAM_COMPILER PROPERTY STRINGS "" clang gcc)

if(GRPC_STREAM_COMPILER)
    if(NOT CMAKE_HOST_SYSTEM_NAME STREQUAL "Linux")
        message(FATAL_ERROR
            "GRPC_STREAM_COMPILER is supported only on Linux; use CMAKE_CXX_COMPILER and a compatible VCPKG_TARGET_TRIPLET on this platform"
        )
    endif()

    if(GRPC_STREAM_COMPILER STREQUAL "clang")
        find_program(GRPC_STREAM_CXX_COMPILER NAMES clang++ REQUIRED)
    elseif(GRPC_STREAM_COMPILER STREQUAL "gcc")
        find_program(GRPC_STREAM_CXX_COMPILER NAMES g++ REQUIRED)
    else()
        message(FATAL_ERROR "GRPC_STREAM_COMPILER must be 'clang' or 'gcc'")
    endif()

    set(CMAKE_CXX_COMPILER "${GRPC_STREAM_CXX_COMPILER}" CACHE FILEPATH "C++ compiler" FORCE)
endif()

if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    if(NOT DEFINED ENV{VCPKG_ROOT})
        message(FATAL_ERROR "Set VCPKG_ROOT or pass -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake")
    endif()

    set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE FILEPATH "vcpkg toolchain file")
endif()

if(NOT EXISTS "${CMAKE_TOOLCHAIN_FILE}")
    message(FATAL_ERROR "CMake toolchain file does not exist: ${CMAKE_TOOLCHAIN_FILE}")
endif()

set(VCPKG_MANIFEST_MODE ON CACHE BOOL "Use dependencies from vcpkg.json")
set(VCPKG_MANIFEST_DIR "${CMAKE_CURRENT_SOURCE_DIR}" CACHE PATH "vcpkg manifest directory")
set(VCPKG_MANIFEST_INSTALL ON CACHE BOOL "Install missing manifest dependencies during configure")

if(NOT VCPKG_TARGET_TRIPLET)
    cmake_host_system_information(RESULT GRPC_STREAM_HOST_PROCESSOR QUERY OS_PLATFORM)

    if(GRPC_STREAM_HOST_PROCESSOR MATCHES "^(x86_64|AMD64|amd64)$")
        set(GRPC_STREAM_VCPKG_ARCH x64)
    elseif(GRPC_STREAM_HOST_PROCESSOR MATCHES "^(aarch64|arm64)$")
        set(GRPC_STREAM_VCPKG_ARCH arm64)
    else()
        message(FATAL_ERROR "Set VCPKG_TARGET_TRIPLET explicitly for host architecture '${GRPC_STREAM_HOST_PROCESSOR}'")
    endif()

    if(CMAKE_HOST_SYSTEM_NAME STREQUAL "Windows")
        set(GRPC_STREAM_DEFAULT_TRIPLET "${GRPC_STREAM_VCPKG_ARCH}-windows-static-md")
    elseif(CMAKE_HOST_SYSTEM_NAME STREQUAL "Linux")
        set(GRPC_STREAM_DEFAULT_TRIPLET "${GRPC_STREAM_VCPKG_ARCH}-linux")
    elseif(CMAKE_HOST_SYSTEM_NAME STREQUAL "Darwin")
        set(GRPC_STREAM_DEFAULT_TRIPLET "${GRPC_STREAM_VCPKG_ARCH}-osx")
    else()
        message(FATAL_ERROR "Set VCPKG_TARGET_TRIPLET explicitly for host system '${CMAKE_HOST_SYSTEM_NAME}'")
    endif()

    set(VCPKG_TARGET_TRIPLET "${GRPC_STREAM_DEFAULT_TRIPLET}" CACHE STRING "vcpkg target triplet")
endif()

project(grpc_stream_client VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(BUILD_SHARED_LIBS OFF)

find_package(Protobuf CONFIG REQUIRED)
find_package(gRPC CONFIG REQUIRED)
find_package(fmt CONFIG REQUIRED)
find_package(quill CONFIG REQUIRED)

set(PROTO_FILE "${CMAKE_CURRENT_SOURCE_DIR}/minikv.proto")
set(PROTO_GENERATED_DIR "${CMAKE_CURRENT_BINARY_DIR}/generated")
set(PROTO_GENERATED_FILES
    "${PROTO_GENERATED_DIR}/minikv.pb.cc"
    "${PROTO_GENERATED_DIR}/minikv.pb.h"
    "${PROTO_GENERATED_DIR}/minikv.grpc.pb.cc"
    "${PROTO_GENERATED_DIR}/minikv.grpc.pb.h"
)

add_custom_command(
    OUTPUT ${PROTO_GENERATED_FILES}
    COMMAND "${CMAKE_COMMAND}" -E make_directory "${PROTO_GENERATED_DIR}"
    COMMAND protobuf::protoc
    ARGS
        "--proto_path=${CMAKE_CURRENT_SOURCE_DIR}"
        "--cpp_out=${PROTO_GENERATED_DIR}"
        "--grpc_out=${PROTO_GENERATED_DIR}"
        "--plugin=protoc-gen-grpc=$<TARGET_FILE:gRPC::grpc_cpp_plugin>"
        "${PROTO_FILE}"
    DEPENDS "${PROTO_FILE}" protobuf::protoc gRPC::grpc_cpp_plugin
    COMMENT "Generating C++ protobuf and gRPC sources"
    VERBATIM
)

add_library(minikv_proto STATIC ${PROTO_GENERATED_FILES})
target_include_directories(minikv_proto PUBLIC "${PROTO_GENERATED_DIR}")
target_link_libraries(minikv_proto PUBLIC protobuf::libprotobuf gRPC::grpc++)

add_executable(grpc-stream-client src/cpp/main.cpp)
target_link_libraries(grpc-stream-client PRIVATE minikv_proto fmt::fmt quill::quill)

if(MSVC)
    target_compile_options(grpc-stream-client PRIVATE /W4 /permissive-)
else()
    target_compile_options(grpc-stream-client PRIVATE -Wall -Wextra -Wpedantic)
endif()

set(GRPC_STREAM_OUTPUT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/out/cpp")
set_target_properties(grpc-stream-client PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${GRPC_STREAM_OUTPUT_DIR}"
)

foreach(CONFIGURATION Debug Release RelWithDebInfo MinSizeRel)
    string(TOUPPER "${CONFIGURATION}" CONFIGURATION_UPPER)
    set_target_properties(grpc-stream-client PROPERTIES
        "RUNTIME_OUTPUT_DIRECTORY_${CONFIGURATION_UPPER}" "${GRPC_STREAM_OUTPUT_DIR}"
    )
endforeach()
