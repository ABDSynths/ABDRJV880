cmake_minimum_required(VERSION 3.22)
project(ABDRJV880 VERSION 0.1.2 LANGUAGES C CXX)
if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

if(DEFINED ENV{ABDSHARED_CODE_DIR} AND NOT DEFINED ABDSHARED_CODE_DIR)
    set(ABDSHARED_CODE_DIR "$ENV{ABDSHARED_CODE_DIR}")
endif()
if(NOT DEFINED ABDSHARED_CODE_DIR OR "${ABDSHARED_CODE_DIR}" STREQUAL "")
    set(ABDSHARED_CODE_DIR "${CMAKE_CURRENT_LIST_DIR}/../../ABDShared/Code")
endif()
include("${ABDSHARED_CODE_DIR}/PluginWrapper/ABDRSynthTemplate.cmake")

set(JV880_ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
include("${JV880_ROOT}/DspSources.cmake")

abd_synth_template_dry(
    TARGET ABDRJV880
    ROOT_DIR "${JV880_ROOT}"
    ENGINE_LIB abdrjv880_engine
    SOURCES ${ABDRJV880_ADAPTER_SOURCES}
    COMPILE_DEFS ABDRJV880_HAS_WORKSPACE_SEEDER=1
    LINK_LIBS ABDShared::StructuredRompler ABDShared::SynthEngines ABDShared::SynthCore ABDShared::DspCore ABDShared::DspEffects ABDShared::DiagnosticProbe ABDShared::PluginWrapper
    GOLDEN_FILE "${JV880_ROOT}/Tests/fixtures/golden_audio.json"
)

add_executable(ABDRJV880_DrySmoke "${JV880_ROOT}/Tests/Jv880DrySmoke.cpp")
target_link_libraries(ABDRJV880_DrySmoke PRIVATE abdrjv880_engine)
target_compile_definitions(ABDRJV880_DrySmoke PRIVATE ABDRJV880_TEST_BANK_PATH="${JV880_ROOT}/../WORKING FOLDER/ABDSynths/ABDRJV880/Banks/Factory/Roland_JV880.abdbank")

enable_testing()
add_test(NAME ABDRJV880_DrySmoke COMMAND ABDRJV880_DrySmoke)
