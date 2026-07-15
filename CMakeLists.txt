cmake_minimum_required(VERSION 3.10)
project(sfg_unitree_sdk2 VERSION 2.0.2)

include(CMakePackageConfigHelpers)
include(ExternalProject)
include(GNUInstallDirs)

find_package(Threads REQUIRED)

function(add_external_dependency target_name)
    cmake_parse_arguments(ARG "" "REPOSITORY;TAG;LIBRARY_NAME" "CMAKE_ARGS;DEPENDS" ${ARGN})

    set(install_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_name}_install")
    set(source_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_name}_source")
    set(build_directory "${CMAKE_CURRENT_BINARY_DIR}/${target_name}_build")

    ExternalProject_Add(${target_name}_external_project
        GIT_REPOSITORY "${ARG_REPOSITORY}"
        GIT_TAG "${ARG_TAG}"

        SOURCE_DIR "${source_directory}"
        BINARY_DIR "${build_directory}"

        CMAKE_ARGS
        -DCMAKE_INSTALL_PREFIX=${install_directory}
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
        -DBUILD_SHARED_LIBS=OFF
        -DCMAKE_POSITION_INDEPENDENT_CODE=ON
        ${ARG_CMAKE_ARGS}

        LOG_CONFIGURE 1
        LOG_BUILD 1

        DEPENDS ${ARG_DEPENDS}
    )

    add_library("${target_name}" STATIC IMPORTED)
    set_target_properties("${target_name}" PROPERTIES IMPORTED_LOCATION "${install_directory}/lib/${ARG_LIBRARY_NAME}")
    add_dependencies("${target_name}" "${target_name}_external_project")
    set("${target_name}_install_directory" "${install_directory}" PARENT_SCOPE)
endfunction()

# ########################################################################################################
# Add CycloneDDS, CycloneDDS C++ Wrapper, and Unitree SDK2.                                              #
# ########################################################################################################
add_external_dependency(ddsc
    REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds.git"
    TAG "0.10.2"
    LIBRARY_NAME "libddsc.a"
    CMAKE_ARGS
    -DENABLE_SECURITY=OFF
    -DENABLE_SSL=OFF
    -DENABLE_SHM=OFF
)

add_external_dependency(ddscxx
    REPOSITORY "https://github.com/eclipse-cyclonedds/cyclonedds-cxx.git"
    TAG "0.10.2"
    LIBRARY_NAME "libddscxx.a"
    CMAKE_ARGS
    -DENABLE_SHM=OFF
    -DCycloneDDS_DIR=${ddsc_install_directory}/lib/cmake/CycloneDDS
    DEPENDS "ddsc_external_project"
)

add_external_dependency(unitree
    REPOSITORY "https://github.com/unitreerobotics/unitree_sdk2.git"
    TAG "${PROJECT_VERSION}"
    LIBRARY_NAME "libunitree_sdk2.a"
    CMAKE_ARGS
    -DBUILD_EXAMPLES=OFF
)

# ########################################################################################################
# Create merged library by combining the static libraries from above.                                    #
# ########################################################################################################
set(merged_library_path "${CMAKE_BINARY_DIR}/${CMAKE_STATIC_LIBRARY_PREFIX}${PROJECT_NAME}${CMAKE_STATIC_LIBRARY_SUFFIX}")

set(mri_script_content "CREATE \"${merged_library_path}\"\n")
string(APPEND mri_script_content "ADDLIB \"$<TARGET_FILE:ddsc>\"\n")
string(APPEND mri_script_content "ADDLIB \"$<TARGET_FILE:ddscxx>\"\n")
string(APPEND mri_script_content "ADDLIB \"$<TARGET_FILE:unitree>\"\n")
string(APPEND mri_script_content "SAVE\n")
string(APPEND mri_script_content "END\n")

set(mri_script_path "${CMAKE_CURRENT_BINARY_DIR}/library_merger.mri")
file(GENERATE OUTPUT "${mri_script_path}" CONTENT "${mri_script_content}")

add_custom_command(
    OUTPUT "${merged_library_path}"
    DEPENDS ddsc ddscxx unitree
    COMMAND "${CMAKE_AR}" -M <"${mri_script_path}"
    COMMENT "Merging static libraries into '${merged_library_path}'."
)
add_custom_target(library_merger ALL DEPENDS "${merged_library_path}")

# ########################################################################################################
# Create the main target as an interface library that refers to the installed static library            #
# ########################################################################################################
set(export_name "${PROJECT_NAME}_targets")
add_library("${PROJECT_NAME}" INTERFACE)
add_dependencies("${PROJECT_NAME}" library_merger)
target_link_libraries("${PROJECT_NAME}" INTERFACE
    Threads::Threads
)
target_include_directories("${PROJECT_NAME}" INTERFACE
    $<BUILD_INTERFACE:${ddsc_install_directory}/include>
    $<BUILD_INTERFACE:${ddscxx_install_directory}/include>
    $<BUILD_INTERFACE:${unitree_install_directory}/include>
    $<INSTALL_INTERFACE:include>
    $<INSTALL_INTERFACE:include/ddscxx>
)

target_link_libraries("${PROJECT_NAME}" INTERFACE
    $<BUILD_INTERFACE:${merged_library_path}>
    $<INSTALL_INTERFACE:${CMAKE_STATIC_LIBRARY_PREFIX}${PROJECT_NAME}${CMAKE_STATIC_LIBRARY_SUFFIX}>
)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY ExactVersion
)
configure_package_config_file(
    "cmake/${PROJECT_NAME}Config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
)

install(DIRECTORY
    "${ddsc_install_directory}/include/"
    "${ddscxx_install_directory}/include/"
    "${unitree_install_directory}/include/"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)
install(FILES
    "${merged_library_path}"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}"
)
install(TARGETS "${PROJECT_NAME}"
    EXPORT "${export_name}"
)
install(EXPORT "${export_name}"
    FILE "${PROJECT_NAME}Targets.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}"
)