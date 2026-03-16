cmake_minimum_required(VERSION 3.13...3.27)

include(../pico-sdk/pico_sdk_init.cmake)
project(hello-sdk C CXX ASM)

# initialize the Raspberry Pi Pico SDK
pico_sdk_init()

add_executable(hello_sdk
    hello_sdk.c
)
target_link_libraries(hello_sdk pico_stdlib)
target_compile_options(hello_sdk PRIVATE
    -Og
    -g3
)
pico_add_extra_outputs(hello_sdk)
