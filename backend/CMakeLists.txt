cmake_minimum_required(VERSION 3.16)
project(VoiceAssistant_SDK_2)
set(CMAKE_CXX_STANDARD 17)

find_package(PkgConfig REQUIRED)
pkg_check_modules(PQXX REQUIRED libpqxx)

add_executable(server main.cpp)
include_directories(${PQXX_INCLUDE_DIRS})
target_link_libraries(server ${PQXX_LIBRARIES})
