include(FetchContent)

if(WIN32)
    # Force yaml-cpp to use the dynamic MSVC runtime (/MD) to match Qt
    set(YAML_MSVC_SHARED_RT ON CACHE BOOL "" FORCE)
    set(YAML_CPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
endif()

FetchContent_Declare(
    yaml-cpp
    GIT_REPOSITORY https://github.com/jbeder/yaml-cpp.git
    #GIT_TAG 0.9.0
)

FetchContent_MakeAvailable(yaml-cpp)

link_libraries(
    yaml-cpp::yaml-cpp
)





qt6_add_qml_module(EditYaml 
        URI EditYaml 
        VERSION 1.0
        SOURCES
            EditYamlType.cpp 
            
        QML_FILES
            EditYamlComponent.qml 
            

        RESOURCES
            icons/content_copy_FILL0_wght400_GRAD0_opsz24.svg 
            icons/control_point_black_24dp.svg 
            icons/edit_FILL0_wght400_GRAD0_opsz48.svg 
            icons/move_down_black_24dp.svg 
            icons/move_up_black_24dp.svg 
            icons/remove_circle_outline_black_24dp.svg 
            
            
        )