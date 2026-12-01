cmake_minimum_required(VERSION 3.20...4.5)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
  message(FATAL_ERROR "In-source builds are not allowed. Try 'cmake -B build'")
endif()

project(BuildGCC LANGUAGES C CXX)

include(GNUInstallDirs)
include(cmake/ExtProj.cmake)

list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_LIST_DIR}/cmake)

# must be before options.cmake
find_package(Autotools REQUIRED)
message(STATUS "Autotools: ${AUTOCONF_VERSION}")

find_package(FLEX REQUIRED)

include(options.cmake)

if(DEFINED ENV{CONDA_PREFIX})
  message(FATAL_ERROR "Please deactivate conda environment to avoid errors:
  conda deactivate")
endif()

find_program(awk NAMES awk REQUIRED)
message(STATUS "awk: ${awk}")


set(LDFLAGS $ENV{LDFLAGS})
string(APPEND LDFLAGS " ${CMAKE_LIBRARY_PATH_FLAG}${CMAKE_INSTALL_FULL_LIBDIR}")
string(APPEND LDFLAGS " -Wl,-rpath,${CMAKE_INSTALL_FULL_LIBDIR}")

if(APPLE)
  # AppleClang 15.0:
  # ld: Assertion failed: (resultIndex < sectData.atoms.size()), function findAtom, file Relocations.cpp, line 1336.
  # https://developer.apple.com/documentation/xcode-release-notes/xcode-15-release-notes#Linking
  # maybe try old linker -ld64

  execute_process(COMMAND xcrun --sdk macosx --show-sdk-path
  OUTPUT_VARIABLE out OUTPUT_STRIP_TRAILING_WHITESPACE
  COMMAND_ERROR_IS_FATAL ANY
  TIMEOUT 10
  )
  message(STATUS "SDK Hint: ${out}")

  set(CMAKE_FIND_FRAMEWORK "NEVER")

  find_path(native_include NAMES stdio.h
  HINTS ${out}
  REQUIRED
  )
  string(APPEND CMAKE_C_FLAGS " -I${native_include}")

  find_library(macsys NAMES System
  HINTS ${out}/usr/lib
  REQUIRED
  )

  cmake_path(GET macsys PARENT_PATH native_lib)
  string(APPEND LDFLAGS " ${CMAKE_LIBRARY_PATH_FLAG}${native_lib}")
  string(APPEND LDFLAGS " -Wl,-rpath,${native_lib}")
  set(LIBRARY_PATH LIBRARY_PATH=${native_lib})
  if(DEFINED ENV{LIBRARY_PATH})
    # necessary to avoid GCC error
    # checking LIBRARY_PATH variable... contains current directory
    # configure: error:
    # *** LIBRARY_PATH shouldn't contain the current directory when
    # *** building gcc. Please change the environment variable
    # *** and run configure again.
    string(APPEND LIBRARY_PATH ":$ENV{LIBRARY_PATH}")
  endif()
  message(STATUS "${LIBRARY_PATH}")
elseif(UNIX)
  set(LD_LIBRARY_PATH LD_LIBRARY_PATH=${CMAKE_INSTALL_PREFIX}/lib:$ENV{LD_LIBRARY_PATH})
  message(STATUS "${LD_LIBRARY_PATH}")
endif()


message(STATUS "GCC: ${gcc_url}")
message(STATUS "CMAKE_C_FLAGS: ${CMAKE_C_FLAGS}")
message(STATUS "LDFLAGS: ${LDFLAGS}")

include(cmake/gmp.cmake)
message(STATUS "GMP_ROOT: ${GMP_ROOT}")

include(cmake/isl.cmake)
message(STATUS "ISL_ROOT: ${ISL_ROOT}")

include(cmake/mpfr.cmake)
message(STATUS "MPFR_ROOT: ${MPFR_ROOT}")

include(cmake/mpc.cmake)
message(STATUS "MPC_ROOT: ${MPC_ROOT}")

if(zstd)
  include(cmake/zstd.cmake)
else()
  add_custom_target(ZSTD)
endif()

include(cmake/gcc.cmake)

# --- testing

set(gcc_exe ${CMAKE_INSTALL_PREFIX}/bin/gcc)
set(gpp_exe ${CMAKE_INSTALL_PREFIX}/bin/g++)
set(gfortran_exe ${CMAKE_INSTALL_PREFIX}/bin/gfortran)

enable_testing()

add_test(NAME GCCversion COMMAND ${gcc_exe} --version)
set_tests_properties(GCCversion PROPERTIES PASS_REGULAR_EXPRESSION "gcc.*${gcc_version}")

file(GENERATE OUTPUT test_gcc_compile.c CONTENT
[=[
#include <stdio.h>
int main(void) {
  printf("%s\n", __VERSION__);
  return 0; }
]=])

add_test(NAME GCCcompile COMMAND ${gcc_exe} -o test_gcc_compile test_gcc_compile.c)
set_tests_properties(GCCcompile PROPERTIES
FIXTURES_SETUP GCC
)

add_test(NAME GCCRun COMMAND ${CMAKE_CURRENT_BINARY_DIR}/test_gcc_compile)
set_tests_properties(GCCRun PROPERTIES
FIXTURES_REQUIRED GCC
PASS_REGULAR_EXPRESSION "${gcc_version}"
)

add_test(NAME GppVersion COMMAND ${gpp_exe} --version)
set_tests_properties(GppVersion PROPERTIES
PASS_REGULAR_EXPRESSION "g\\+\\+.*${gcc_version}"
DISABLED $<NOT:$<BOOL:${cpp}>>
)

file(GENERATE OUTPUT test_gpp_version.cpp CONTENT
[=[
#include <iostream>
int main() {
std::cout << __VERSION__ << "\n";
return 0; }
]=])

add_test(NAME GppCompile COMMAND ${gpp_exe} -o test_gpp_version test_gpp_version.cpp)
set_tests_properties(GppCompile PROPERTIES
FIXTURES_SETUP Gpp
DISABLED $<NOT:$<BOOL:${cpp}>>
)

add_test(NAME GppRun COMMAND ${CMAKE_CURRENT_BINARY_DIR}/test_gpp_version)
set_tests_properties(GppRun PROPERTIES
FIXTURES_REQUIRED Gpp
DISABLED $<NOT:$<BOOL:${cpp}>>
PASS_REGULAR_EXPRESSION "${gcc_version}"
)

add_test(NAME GFortranVersion COMMAND ${gfortran_exe} --version)
set_tests_properties(GFortranVersion PROPERTIES
PASS_REGULAR_EXPRESSION "GNU Fortran.*${gcc_version}"
DISABLED $<NOT:$<BOOL:${fortran}>>
)

file(GENERATE OUTPUT test_fortran_compile.f90 CONTENT "program test
use, intrinsic :: iso_fortran_env
print '(a)', compiler_version()
print '(a)', compiler_options()
end program")

add_test(NAME GfortranCompile COMMAND ${gfortran_exe} -o test_fortran_compile test_fortran_compile.f90)
set_tests_properties(GfortranCompile PROPERTIES
FIXTURES_SETUP Gfortran
DISABLED $<NOT:$<BOOL:${fortran}>>
)

add_test(NAME GfortranRun COMMAND ${CMAKE_CURRENT_BINARY_DIR}/test_fortran_compile)
set_tests_properties(GfortranRun PROPERTIES
FIXTURES_REQUIRED Gfortran
DISABLED $<NOT:$<BOOL:${fortran}>>
PASS_REGULAR_EXPRESSION "GCC.*${gcc_version}"
)

add_test(NAME zstd COMMAND ${gcc_exe} -v)
set_tests_properties(zstd PROPERTIES
PASS_REGULAR_EXPRESSION "Supported LTO compression algorithms:.*zstd"
DISABLED $<NOT:$<BOOL:${zstd}>>
)

file(GENERATE OUTPUT .gitignore CONTENT "*")

message(STATUS "Using ${Ncpu} parallel jobs")

include(FeatureSummary)

add_feature_info(ZSTD zstd "Zstandard compression library")
add_feature_info(ISL isl "Integer Set Library")
add_feature_info(Cpp cpp "C++ compiler")
add_feature_info(Fortran fortran "Fortran compiler")
add_feature_info(GCOV gcov "GNU coverage tool")
add_feature_info(LTO lto "Link Time Optimization")

feature_summary(WHAT ENABLED_FEATURES DISABLED_FEATURES)
