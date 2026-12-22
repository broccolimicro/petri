# This module is included by the Bok root build.
set(sources
    petri/composition.cpp
    petri/graph.cpp
    petri/iterator.cpp
    petri/node.cpp
    petri/path.cpp
    petri/reachability.cpp
    petri/state.cpp
    petri/tree.cpp
)
add_library(bok_petri STATIC ${sources})
target_include_directories(bok_petri PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_petri PUBLIC bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/complete.cpp
        tests/composition.cpp
        tests/distance.cpp
        tests/group.cpp
        tests/partial_composition.cpp
        tests/select.cpp
        tests/synthesis.cpp
    )
    if(test_sources)
        add_executable(bok_petri_test ${test_sources})
        target_include_directories(bok_petri_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_petri_test PRIVATE bok_petri bok_common GTest::gtest_main)
        add_test(NAME petri COMMAND bok_petri_test)
    endif()
endif()
