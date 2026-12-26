set(UNIT_TEST_SOURCES
    test_bucket_container.cc
    test_c_interface.cc
    test_constructor.cc
    test_hash_properties.cc
    test_heterogeneous_compare.cc
    test_iterator.cc
    test_locked_table.cc
    test_maximum_hashpower.cc
    test_minimum_load_factor.cc
    test_noncopyable_types.cc
    test_resize.cc
    test_user_exceptions.cc

    acutest.h
    int_int_table.cc
    test_runner.cc
    unit_test_util.cc
    unit_test_util.hh
)

include(CheckCXXCompilerFlag)
set(UNIT_TEST_DEBUG_FLAGS -g -fno-omit-frame-pointer)
check_cxx_compiler_flag("${UNIT_TEST_DEBUG_FLAGS}" LIBCUCKOO_HAS_DEBUG_FLAGS)
if(NOT LIBCUCKOO_HAS_DEBUG_FLAGS)
    unset(UNIT_TEST_DEBUG_FLAGS)
endif()

function(add_unit_tests target sanitizer)
    if(sanitizer)
        # Check that the compiler can also link the sanitizer runtime.
        set(CMAKE_TRY_COMPILE_TARGET_TYPE EXECUTABLE)
        set(CMAKE_REQUIRED_LIBRARIES "${sanitizer}")
        check_cxx_compiler_flag("${sanitizer}" LIBCUCKOO_HAS_${target})
        if(NOT LIBCUCKOO_HAS_${target})
            return()
        endif()
    endif()

    add_executable(${target} ${UNIT_TEST_SOURCES})
    target_compile_options(${target} PRIVATE ${UNIT_TEST_DEBUG_FLAGS} ${sanitizer})
    target_link_libraries(${target} PRIVATE libcuckoo ${sanitizer})
    add_test(NAME ${target} COMMAND ${target})
endfunction()

add_unit_tests(unit_tests "")
option(BUILD_SANITIZER_TESTS "Build ASan and TSan unit tests when supported" ON)
if(BUILD_SANITIZER_TESTS)
    add_unit_tests(unit_tests_asan -fsanitize=address)
    add_unit_tests(unit_tests_tsan -fsanitize=thread)
endif()
