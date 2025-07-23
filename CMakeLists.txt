cmake_minimum_required(VERSION 3.10)
project(unitree_sdk2_static VERSION 2.0.2)

include(CMakePackageConfigHelpers)
include(ExternalProject)
include(GNUInstallDirs)

find_package(Threads REQUIRED)

function(add_external_dependency target_base_name)
    cmake_parse_arguments(ARG "" "REPOSITORY;TAG" "CMAKE_ARGS;DEPENDS" ${ARGN})

    set(install_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_base_name}_install")
    set(source_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_base_name}_source")
    set(build_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_base_name}_build")

    ExternalProject_Add(external_project_${target_base_name}
        GIT_REPOSITORY ${ARG_REPOSITORY}
        GIT_TAG ${ARG_TAG}

        SOURCE_DIR ${source_directory}
        BINARY_DIR ${build_directory}

        CMAKE_ARGS
        -DCMAKE_INSTALL_PREFIX=${install_directory}
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
        -DBUILD_SHARED_LIBS=OFF
        ${ARG_CMAKE_ARGS}

        LOG_CONFIGURE 1
        LOG_BUILD 1

        DEPENDS ${ARG_DEPENDS}
    )

    # Return the install directory path to the caller.
    set(ext_install_directory ${install_directory} PARENT_SCOPE)
endfunction()

# ########################################################################################################
# CycloneDDS                                                                                             #
# ########################################################################################################
add_external_dependency(cyclonedds
    REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds.git"
    TAG "0.10.2"
    CMAKE_ARGS
    -DENABLE_SECURITY=OFF
    -DENABLE_SSL=OFF
    -DENABLE_SHM=OFF
)
set(cyclonedds_install_directory ${ext_install_directory})
set(cyclonedds_target_name "ddsc")

add_library("${cyclonedds_target_name}" STATIC IMPORTED GLOBAL)
set_target_properties("${cyclonedds_target_name}" PROPERTIES IMPORTED_LOCATION "${cyclonedds_install_directory}/lib/libddsc.a")
add_dependencies("${cyclonedds_target_name}" "external_project_cyclonedds")
target_link_libraries("${cyclonedds_target_name}" INTERFACE "Threads::Threads")
target_include_directories("${cyclonedds_target_name}" INTERFACE
    $<BUILD_INTERFACE:${cyclonedds_install_directory}/include>
    $<INSTALL_INTERFACE:include>
)

# ########################################################################################################
# CycloneDDS C++ Bindings                                                                                #
# ########################################################################################################
add_external_dependency(cyclonedds_cxx
    REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds-cxx.git"
    TAG "0.10.2"
    CMAKE_ARGS
    -DENABLE_SHM=OFF
    -DCycloneDDS_DIR=${cyclonedds_install_directory}/lib/cmake/CycloneDDS
    DEPENDS "external_project_cyclonedds"
)
set(cyclonedds_cxx_install_directory ${ext_install_directory})
set(cyclonedds_cxx_target_name "ddscxx")

add_library("${cyclonedds_cxx_target_name}" STATIC IMPORTED GLOBAL)
set_target_properties("${cyclonedds_cxx_target_name}" PROPERTIES IMPORTED_LOCATION "${cyclonedds_cxx_install_directory}/lib/libddscxx.a")
add_dependencies("${cyclonedds_cxx_target_name}" "external_project_cyclonedds_cxx")
target_link_libraries("${cyclonedds_cxx_target_name}" INTERFACE "Threads::Threads")
target_include_directories("${cyclonedds_cxx_target_name}" INTERFACE
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include>
    $<BUILD_INTERFACE:${cyclonedds_cxx_install_directory}/include/ddscxx>
    $<INSTALL_INTERFACE:include>
    $<INSTALL_INTERFACE:include/ddscxx>
)

# ########################################################################################################
# Unitree SDK2                                                                                           #
# ########################################################################################################
add_external_dependency(unitree_sdk2
    REPOSITORY "https://github.com/unitreerobotics/unitree_sdk2.git"
    TAG "2.0.2"
    CMAKE_ARGS
    -DBUILD_EXAMPLES=OFF
)
set(unitree_sdk2_install_directory ${ext_install_directory})
set(unitree_sdk2_target_name "unitree_sdk2")

add_library("${unitree_sdk2_target_name}" STATIC IMPORTED GLOBAL)
set_target_properties("${unitree_sdk2_target_name}" PROPERTIES IMPORTED_LOCATION "${unitree_sdk2_install_directory}/lib/libunitree_sdk2.a")
add_dependencies("${unitree_sdk2_target_name}" "external_project_unitree_sdk2")
target_link_libraries("${unitree_sdk2_target_name}" INTERFACE "${cyclonedds_cxx_target_name}" "${cyclonedds_target_name}" "Threads::Threads")
target_include_directories("${unitree_sdk2_target_name}" INTERFACE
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
    "${unitree_sdk2_target_name}"
    "${cyclonedds_cxx_target_name}"
    "${cyclonedds_target_name}"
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