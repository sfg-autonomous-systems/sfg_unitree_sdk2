cmake_minimum_required(VERSION 3.10)
project(unitree_sdk2_merged VERSION 2.0.2)

include(CMakePackageConfigHelpers)
include(ExternalProject)
include(GNUInstallDirs)

find_package(Threads REQUIRED)

# ########################################################################################################
# CycloneDDS                                                                                             #
# ########################################################################################################
set(cyclonedds_install_directory "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds_install")

ExternalProject_Add(cyclonedds_build
    GIT_REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds.git"
    GIT_TAG "0.10.2"

    SOURCE_DIR "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds"
    BINARY_DIR "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds_build"

    CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${cyclonedds_install_directory}
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_SHARED_LIBS=OFF
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON
    -DENABLE_SECURITY=OFF
    -DENABLE_SSL=OFF
    -DENABLE_SHM=OFF

    LOG_CONFIGURE 1
    LOG_BUILD 1
)

add_library(ddsc STATIC IMPORTED GLOBAL)
set_target_properties(ddsc PROPERTIES IMPORTED_LOCATION "${cyclonedds_install_directory}/lib/libddsc.a")
add_dependencies(ddsc cyclonedds_build)
target_link_libraries(ddsc INTERFACE Threads::Threads)
target_include_directories(ddsc INTERFACE
    $<BUILD_INTERFACE:${cyclonedds_install_directory}/include>
    $<INSTALL_INTERFACE:include>
)

# ########################################################################################################
# CycloneDDS C++ Bindings                                                                                #
# ########################################################################################################
set(cyclonedds_cxx_install_directory "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds_cxx_install")

ExternalProject_Add(cyclonedds_cxx_build
    GIT_REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds-cxx.git"
    GIT_TAG "0.10.2"

    SOURCE_DIR "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds_cxx"
    BINARY_DIR "${CMAKE_CURRENT_BINARY_DIR}/cyclonedds_cxx_build"

    CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${cyclonedds_cxx_install_directory}
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_SHARED_LIBS=OFF
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON
    -DENABLE_SHM=OFF
    -DCycloneDDS_DIR=${cyclonedds_install_directory}/lib/cmake/CycloneDDS

    LOG_CONFIGURE 1
    LOG_BUILD 1
)

add_library(ddscxx STATIC IMPORTED GLOBAL)
set_target_properties(ddscxx PROPERTIES IMPORTED_LOCATION "${cyclonedds_cxx_install_directory}/lib/libddscxx.a")
add_dependencies(ddscxx cyclonedds_cxx_build)
target_link_libraries(ddscxx INTERFACE Threads::Threads)
target_include_directories(ddscxx INTERFACE
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include>
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include/ddscxx>
    $<INSTALL_INTERFACE:include>
    $<INSTALL_INTERFACE:include/ddscxx>
)

# ########################################################################################################
# Unitree SDK2                                                                                           #
# ########################################################################################################
set(unitree_sdk2_install_directory "${CMAKE_CURRENT_BINARY_DIR}/unitree_sdk2_install")

ExternalProject_Add(unitree_sdk2_build
    GIT_REPOSITORY "https://github.com/unitreerobotics/unitree_sdk2.git"
    GIT_TAG "2.0.2"

    SOURCE_DIR "${CMAKE_CURRENT_BINARY_DIR}/unitree_sdk2"
    BINARY_DIR "${CMAKE_CURRENT_BINARY_DIR}/unitree_sdk2_build"

    CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${unitree_sdk2_install_directory}
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_SHARED_LIBS=OFF
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON
    -DBUILD_EXAMPLES=OFF

    LOG_CONFIGURE 1
    LOG_BUILD 1
)

add_library(unitree_sdk2 STATIC IMPORTED GLOBAL)
set_target_properties(unitree_sdk2 PROPERTIES IMPORTED_LOCATION "${unitree_sdk2_install_directory}/lib/libunitree_sdk2.a")
add_dependencies(unitree_sdk2 unitree_sdk2_build)
target_link_libraries(unitree_sdk2 INTERFACE ddsc ddscxx Threads::Threads)
target_include_directories(unitree_sdk2 INTERFACE
    $<BUILD_INTERFACE:${unitree_sdk2_install_directory}/include>
    $<INSTALL_INTERFACE:include>
)

# ########################################################################################################
# Unitree SDK2 Shared                                                                                    #
# ########################################################################################################
set(export_name ${PROJECT_NAME}_targets)
add_library(${PROJECT_NAME} INTERFACE)
target_include_directories(${PROJECT_NAME} INTERFACE
    $<BUILD_INTERFACE:${cyclonedds_install_directory}/include>
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include>
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include/ddscxx>
    $<BUILD_INTERFACE:${unitree_sdk2_install_directory}/include>
    $<INSTALL_INTERFACE:include>
    $<INSTALL_INTERFACE:include/ddscxx>
)
target_link_libraries(${PROJECT_NAME} INTERFACE
    unitree_sdk2
    ddscxx
    ddsc
    Threads::Threads
)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
)
configure_package_config_file(
    "cmake/${PROJECT_NAME}Config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
)

install(DIRECTORY
    "${cyclonedds_install_directory}/include/"
    "${cyclonedds_cxx_install_directory}/include/"
    "${unitree_sdk2_install_directory}/include/"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)
install(FILES
    "${cyclonedds_install_directory}/lib/libddsc.a"
    "${cyclonedds_cxx_install_directory}/lib/libddscxx.a"
    "${unitree_sdk2_install_directory}/lib/libunitree_sdk2.a"
    DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
)
install(TARGETS ${PROJECT_NAME}
    EXPORT ${export_name}
)
install(EXPORT ${export_name}
    FILE "${PROJECT_NAME}Targets.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}"
)