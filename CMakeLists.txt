cmake_minimum_required(VERSION 3.10)
project(print VERSION 0.1.1) # Задали версию, которая видна в логах CPack

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 1. Сборка основной библиотеки
add_library(print SHARED sources/print.cpp)

target_include_directories(print PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)

# 2. Блок тестирования с автоматической загрузкой GTest из сети
if(BUILD_TESTS)
  include(FetchContent)
  FetchContent_Declare(
    googletest
    URL https://github.com
  )
  # Для экономии времени сборки в CI отключаем тесты самого GTest
  set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
  FetchContent_MakeAvailable(googletest)

  enable_testing()
  add_executable(test1 test/test1.cpp)
  target_link_libraries(test1 print GTest::gtest_main)
  add_test(NAME test1 COMMAND test1)
endif()

# 3. Инсталляция
install(TARGETS print EXPORT print-config DESTINATION lib)
install(DIRECTORY include/ DESTINATION include)

# 4. Настройка CPack метаданных для успешной сборки DEB/RPM пакетов
set(CPACK_PACKAGE_CONTACT "g3rasik <g3rasik@example.com>") # ТРЕБУЕМЫЙ ФИКС ДЛЯ DEB
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Simple print library")
set(CPACK_PACKAGE_VENDOR "g3rasik")

include(CPack)
