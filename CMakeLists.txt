cmake_minimum_required(VERSION 3.28) #throws warning
set(CMAKE_CXX_STANDARD 11)
project(InertialDriver)

include_directories(include)

#adding InertialDriver library, the library is a ìn interface because it's .hpp not .cpp
#to add a .cpp library use the SHARED attribute instead
add_library(libinertialdriver INTERFACE src/InertialDriver.hpp)

#adding MyVector library
add_library(libmyvector INTERFACE)
#apparently not necessary because it works anyway
# target_include_directories(libmyvector INTERFACE
#     $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
#     $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
# )

#command used to create executable
add_executable(main test/InertialDriverTest.cpp)
#linking libraries with main
target_link_libraries(main libmyvector libinertialdriver)

#installing libraries in project
install(TARGETS libmyvector libinertialdriver
    LIBRARY DESTINATION lib
    INCLUDES DESTINATION include
)