
cmake_minimum_required(VERSION 3.5)
project(minkindr)

find_package(ament_cmake REQUIRED)
find_package(Threads REQUIRED)
find_package(Eigen3 REQUIRED)

# Export include directories for downstream packages
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)
install(DIRECTORY include/ DESTINATION include)
ament_export_include_directories(include)
ament_export_dependencies(Eigen3)

# Provide an INTERFACE target so other packages can link to minkindr::minkindr
add_library(minkindr INTERFACE)
target_include_directories(minkindr INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)
add_library(minkindr::minkindr ALIAS minkindr)
# Do not export a non-existent library file for header-only INTERFACE target.

# Optionally add tests if eigen-checks is available
find_path(EIGEN_CHECKS_INCLUDE NAMES "eigen-checks/gtest.h")
if(EIGEN_CHECKS_INCLUDE)
  find_package(ament_cmake_gtest REQUIRED)
  ament_add_gtest(${PROJECT_NAME}_tests
    test/test-main.cc
    test/test-rotation.cc
    test/test-sim3.cc
    test/test-transformation.cc
    test/test-transformation-2d.cc
  )
  if(TARGET ${PROJECT_NAME}_tests)
    target_include_directories(${PROJECT_NAME}_tests PRIVATE ${EIGEN_CHECKS_INCLUDE})
    target_link_libraries(${PROJECT_NAME}_tests ${CMAKE_THREAD_LIBS_INIT} Eigen3::Eigen)
  endif()
else()
  message(STATUS "eigen-checks not found; skipping minkindr tests")
endif()

file(GLOB_RECURSE LibFiles "include/*")
add_custom_target(headers SOURCES ${LibFiles})

ament_package()

