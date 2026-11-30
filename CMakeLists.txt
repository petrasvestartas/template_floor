# template_floor: Vaulted and flat floors: the vaulted rib floor on four columns, and flat floors on two beams, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/floor: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_floor CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_floor: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/floor/...`, the same path as inside wood.
add_library(template_floor STATIC
    src/templates/floor/floor.cpp
    src/templates/floor/floor_guide.cpp
    src/templates/timber_floor/earth_floor.cpp
    src/templates/timber_floor/floor_sizing.cpp
    src/templates/timber_floor/timber_floor.cpp
)
target_include_directories(template_floor PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_floor PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_floor PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_floor REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_FLOOR_EXAMPLES
    templates_floor_1_floorguide
    templates_floor_2_column_model
    templates_floor_3_contacts
    templates_floor_7_contacts_cantilevers
    templates_floor_8_rectangle
    templates_floor_9_orientation
    templates_timber_floor_1_structures
    templates_timber_floor_2_spans
    templates_timber_floor_3_joints
    templates_timber_floor_4_earth
)
foreach(example IN LISTS TEMPLATE_FLOOR_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_floor)
endforeach()

# the element pages' examples that need this template (wood's docs include them from here)
foreach(example IN ITEMS element_edge_straight_column_session)
    ADD_EXE(${example} examples/elements/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_floor)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tests
# ═══════════════════════════════════════════════════════════════════════════
# Each throws with what it measured when a check fails; ctest runs them, from this repository's root.
foreach(test IN ITEMS floor_elements)
    ADD_EXE(${test} tests/${test}.cpp)
    target_link_libraries(${test} PRIVATE template_floor)
    add_test(NAME ${test} COMMAND $<TARGET_FILE:${test}> WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
    set_tests_properties(${test} PROPERTIES LABELS template)
endforeach()
if(MSVC)
    # two Floor objects on the stack overflow the Windows default of 1 MB
    target_link_options(floor_elements PRIVATE /STACK:33554432)
endif()
