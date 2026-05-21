cmake_minimum_required(VERSION 3.10)
project(print)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 1. СНАЧАЛА СОЗДАЕТСЯ БИБЛИОТЕКА PRINT (она должна быть ВНЕ всяких условий)
add_library(print SHARED sources/print.cpp)

target_include_directories(print PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)

# 2. БЛОК ТЕСТОВ (ОБЕРНУТ В IF)
if(BUILD_TESTS)
  find_package(GTest REQUIRED)
  enable_testing()
  add_executable(test1 test/test1.cpp)
  target_link_libraries(test1 print GTest::gtest_main)
  add_test(NAME test1 COMMAND test1)
endif()

# 3. БЛОК УСТАНОВКИ И ПАКЕТИРОВАНИЯ (ТОЖЕ ВНЕ IF)
install(TARGETS print EXPORT print-config DESTINATION lib)
install(DIRECTORY include/ DESTINATION include)

# Подключение CPack должно быть строго один раз в самом конце
include(CPack)
